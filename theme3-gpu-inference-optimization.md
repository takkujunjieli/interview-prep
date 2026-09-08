# 主题 3:GPU 推理优化 —— 把吞吐从 23 拉到 ~310 users/s 并干掉 OOM

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> 归属:tliu-cognitiv · 仓库:`science-ops`、`ML-ray` · 时间:2026-07-06 ~ 07-10(密集救火周)
> **这是整段 GPU 工作里含金量最高的部分。**

---

## 一句话电梯陈述

> 把 `audience-embedding` 服务的吞吐从 **~23 users/s 拉到 ~310 users/s(>10×)**,并用**证伪式 root-cause** 逐一干掉在真实高负载下暴露的 CUDA 崩溃、CUDA grid 上限、显存 OOM 墙,以及被忽视的 CPU 侧瓶颈——每一个数字都直接翻译成"每张 GPU 卡能覆盖多少用户 / 省多少钱"。

---

## S — Situation(背景)

- 主题 2 让服务稳定跑起来了,但**吞吐远低于预期**:线上服务只有 **~23 users/s**,而离线 benchmark(L40S)能到 **310~1000+ users/s**。
- 更糟的是,一旦客户端能把服务喂满,就撞上两堵墙:
  - **crash loop**:build-14 起服务反复崩。
  - **CUDA OOM 墙**:满载 170s 后逐请求 OOM → HTTP 500。
- 关键业务背景:这个服务的 **users/s 直接决定"一天能刷新多少用户的 embedding"和"每个 embedding 花多少 GPU 钱"**。10× 吞吐 = 覆盖 10× 用户 或 省 10× 成本——对成本敏感的 adtech 是实打实的 margin。
- 一个贯穿始终的**数据特性**:URL 浏览历史**长度因人而异**(data-dependent),这让 varlen attention 和 `torch.compile` 反复出问题。

---

## T — Task(目标)

1. **关掉吞吐差距**:找出线上 23 vs benchmark 310 的差在哪,补上。
2. **消灭崩溃与 OOM**:让服务在满载下稳定不挂。
3. 保证优化后**输出与原路径一致**(不能为了快改变 embedding 结果)。

---

## A — Action(做了什么 + 每个决策的思考与 trade-off)

### 决策 3.1:开 `torch.compile(dynamic=true)` + 把 micro_batch 调小
**PR:** [science-ops#219](https://github.com/cognitiv/science-ops/pull/219)

- **发现**:线上服务在跑 **eager**(`/metadata: compile_enabled: false`),而设定预期的 benchmark 是 **compiled** ——这是 23 vs ~310 差距的一大块。
- **选择**:开 `torch.compile` **且 `dynamic=true`**;同时 `micro_batch_size` **256 → 64**。
- **思考**:
  - `dynamic=true` 是因为真实流量的 shape 一直在变(URL 历史长度不同),静态图会 **shape 一变就重编译卡顿**;dynamic 让真流量命中预编译图。
  - micro_batch 从 VRAM 曲线倒推:4096 长度 × 64 行 ≈ 23.5GB / 48GB;256 行 ≈ ~94GB → **必 OOM**(如果一个请求里带了 >64 个长历史用户)。64 也落在实测最优区间。
- **Trade-off**:
  - ✅ 吞吐大幅提升 + 避免大 batch OOM。
  - ❌ compile 引入冷启动/warmup 成本和 dynamic shape 下的重编译风险(→ 决策 3.4 专门治 warmup);micro_batch 小一点单批效率略降,但稳。
  - **判断**:先拿"对齐 benchmark 配置"这块最大、最确定的收益。

### 决策 3.2:证伪式 root-cause 干掉 crash loop(最能体现深度)
**PR:** [science-ops#220](https://github.com/cognitiv/science-ops/pull/220)(gcc)→ [#222](https://github.com/cognitiv/science-ops/pull/222)(临时关 compile 恢复服务)→ [#223](https://github.com/cognitiv/science-ops/pull/223)(真因)

- **过程(关键在于没有乱猜)**:
  1. build-14 崩,第一层是 `torch.compile` 需要**运行时 C 编译器**,镜像缺 gcc([#220](https://github.com/cognitiv/science-ops/pull/220))——修了但没完全好。
  2. 服务还在崩,一度怀疑是 compile,[#222](https://github.com/cognitiv/science-ops/pull/222) **临时关掉 compile 先恢复服务**。
  3. 但他没停在这——在 debug pod 上做**对照实验**证明:`dynamic=False` 和 `dynamic=True` 崩得一样,**连 eager 也崩**。→ 结论:**不是 compile 的锅**。
  4. 真因([#223](https://github.com/cognitiv/science-ops/pull/223)):`_warmup_batch` 造的 dummy 是 64×4096 ≈ 8.7 万个 3-token URL group;v1 encoder 对每个 URL group 跑 **varlen flash attention**,而 `_flash_attention_forward` 把序列数放进一个 **CUDA grid 维度,上限 65535**——超了就崩。
- **选择**:warmup batch **64 → 32**,`torch.compile` **保留**。
- **Trade-off**:
  - ✅ 一行改动解决;不用牺牲 compile 带来的吞吐。
  - ❌ (#222 的临时关 compile)牺牲了性能换即时恢复服务——但这是**对的顺序**:先止血、再找真因、再无损修复。
  - **判断**:体现"证伪式调试"——通过对照实验排除嫌疑(gcc/compile/eager),定位到 CUDA 硬限制这个真根因。

### 决策 3.3:显存 OOM 墙 → `expandable_segments`
**PR:** [science-ops#233](https://github.com/cognitiv/science-ops/pull/233)

- **测量到的现象**:首次满速压测(84.3 users/s = 1.76× build-15)在 170s 撞 OOM 墙:
  - 空闲显存一整天从 **32.7GB 爬到 43.8GB**(离 ~46GB 硬墙只剩 2GB)。
  - 满载下 11 个请求逐个 CUDA OOM → HTTP 500(replica 存活、负载停后自愈)。
- **根因**:默认 CUDA allocator 按**固定大小段**囤积显存,而模型的**张量 shape 从不重复**(URL 历史长度各异),导致段无法复用、空闲显存持续 ratchet 上涨。
- **选择**:`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`,一个环境变量。
- **思考**:expandable_segments 让 allocator 用可扩展段管理显存,不再为每种 shape 囤固定段——正对"shape 从不重复"这个数据特性。
- **Trade-off**:
  - ✅ 一个 env var 解决长期 ratchet;不改模型代码。
  - ❌ expandable_segments 当时相对较新/有轻微管理开销,但远小于 OOM 崩的代价。
  - **判断**:把"数据特性(shape 不重复)"和"allocator 行为"对上号,是这个修复的洞察所在。

### 决策 3.4:warmup 做对(治 dynamic compile 重编译)
**PR:** [ML-ray#27](https://github.com/cognitiv/ML-ray/pull/27)

- **问题**:`URLHistoryEncoder` 的 whole_url 压缩器 gather 的 token-group 数是**数据依赖**的,`dynamic=False` 下每个 batch 都重编译(实测 42 次重编译)。
- **选择**:`POST /warmup` API + settle-loop 预热(反复喂到编译收敛)+ dynamic compile。
- **Trade-off**:✅ 让真流量命中已编译图,避免线上重编译卡顿;❌ 服务启动多一段 warmup 时间(可接受,一次性)。

### 决策 3.5:别忘了 CPU 侧 —— lazy tokenize(33× 提速)
**PR:** [ML-ray#31](https://github.com/cognitiv/ML-ray/pull/31) / [science-ops#232](https://github.com/cognitiv/science-ops/pull/232)

- **洞察**:GPU 优化做得再好,如果 CPU 侧的 tokenize/packing 成了瓶颈,GPU 就在空转烧钱。实测 **tokenize 占请求时间的 38%**。
- **选择**:`pack_users_lazy` —— 每请求 URL memo(实测 **68% 是 batch 内重复**)+ budget 早停(**57-67% 的 URL 被 tokenize 了又丢掉**)。
- **结果**:512-user pack **4.32s → 0.13s(~33×)**,输出 **byte-identical**(无损)。
- **Trade-off**:✅ 巨大 CPU 提速且结果不变;❌ 加了 memo/早停逻辑的复杂度,但有 byte-identical 测试兜底。
- **判断**:体现"端到端"视角——不是只盯 GPU,而是看**整条请求路径**哪里最贵。

---

## R — Result(结果)

- **吞吐 ~23 → ~310 users/s(>10×)**:主要来自对齐 benchmark 配置(compile + 合适 micro_batch)。
- **CUDA OOM 墙消除**:`expandable_segments` 治住了显存 ratchet。
- **crash loop 根因定位并无损修复**:证伪掉 gcc/compile/eager,锁定 CUDA grid 上限,一行 warmup batch 修复、compile 保留。
- **CPU tokenize 33× 提速**且输出逐字节一致。
- 业务含义:同样 GPU 预算下,embedding 管道的用户覆盖能力提升约一个数量级,且在满载下稳定。

---

## 决策哲学小结

> 主题 3 的主线是 **"测量 → 证伪 → 对上数据特性 → 无损修复"**:吞吐差距先归因到可测的配置差(compile off);崩溃靠对照实验排除嫌疑找真因(CUDA grid);OOM 靠把"shape 从不重复"这个数据特性和 allocator 行为对上号;还不忘 CPU 侧的端到端视角。**每个修复都小(常常一个 env var / 一行),但背后是精确的根因定位**——这正是 ML-systems 工程师区别于"调参侠"的地方。

---

## 可能的追问 & 防守要点

| 追问 | 防守要点 |
|---|---|
| "23→310 具体哪来的?" | 主要是线上在跑 eager 而 benchmark 是 compiled;开 dynamic compile + 合适 micro_batch 对齐,是最大一块。可诚实说这是"对齐已知最优配置",非全新发明。 |
| "为什么一度关掉 compile 又开回来?" | 止血优先:先关 compile 恢复服务([#222](https://github.com/cognitiv/science-ops/pull/222)),再用对照实验证明 eager 也崩、真因是 CUDA grid,于是无损修复([#223](https://github.com/cognitiv/science-ops/pull/223))、compile 保留。 |
| "expandable_segments 有副作用吗?" | 有轻微管理开销,但对"shape 从不重复导致段无法复用"这个根因是最对症的解;远小于 OOM 崩的代价。 |
| "怎么保证优化没改变 embedding?" | lazy tokenize 有 byte-identical 验证;micro_batch/compile 只影响吞吐不改数值。 |
| "micro_batch 为什么是 64 不是更大?" | VRAM 曲线:4096×64≈23.5GB/48GB;256 行≈94GB 必 OOM;64 在实测最优区间且留安全余量。 |
