# 主题 3:GPU 推理优化 —— 把吞吐从 23 拉到 ~310 users/s 并干掉 OOM / Theme 3: GPU Inference Optimization — Raising Throughput from 23 to ~310 users/s and Killing OOM

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> *EN:* Interview narrative doc · STAR structure · focused on "the reasoning and trade-offs behind each decision"
> 归属:tliu-cognitiv · 仓库:`science-ops`、`ML-ray` · 时间:2026-07-06 ~ 07-10(密集救火周)
> *EN:* Owner: tliu-cognitiv · Repos: `science-ops`, `ML-ray` · Time: 2026-07-06 ~ 07-10 (intense firefighting week)
> **这是整段 GPU 工作里含金量最高的部分。**
> *EN:* **This is the highest-value part of the entire GPU body of work.**

---

## 一句话电梯陈述 / One-line elevator pitch

> 把 `audience-embedding` 服务的吞吐从 **~23 users/s 拉到 ~310 users/s(>10×)**,并用**证伪式 root-cause** 逐一干掉在真实高负载下暴露的 CUDA 崩溃、CUDA grid 上限、显存 OOM 墙,以及被忽视的 CPU 侧瓶颈——每一个数字都直接翻译成"每张 GPU 卡能覆盖多少用户 / 省多少钱"。
> *EN:* Raised the `audience-embedding` service's throughput from **~23 users/s to ~310 users/s (>10×)**, and used **falsification-style root-causing** to eliminate, one by one, the CUDA crashes, CUDA grid limit, GPU memory OOM wall, and an overlooked CPU-side bottleneck exposed under real high load — every number translating directly into "how many users each GPU card can cover / how much money is saved."

---

## S — Situation(背景 / Background)

- 主题 2 让服务稳定跑起来了,但**吞吐远低于预期**:线上服务只有 **~23 users/s**,而离线 benchmark(L40S)能到 **310~1000+ users/s**。
  *EN:* Theme 2 got the service running stably, but **throughput was far below expectations**: the live service was only **~23 users/s**, while the offline benchmark (L40S) reached **310~1000+ users/s**.
- 更糟的是,一旦客户端能把服务喂满,就撞上两堵墙:
  *EN:* Worse, once a client could saturate the service, it hit two walls:
  - **crash loop**:build-14 起服务反复崩。
    *EN:* **crash loop**: from build-14, the service crashed repeatedly.
  - **CUDA OOM 墙**:满载 170s 后逐请求 OOM → HTTP 500。
    *EN:* **CUDA OOM wall**: after 170s at full load, per-request OOM → HTTP 500.
- 关键业务背景:这个服务的 **users/s 直接决定"一天能刷新多少用户的 embedding"和"每个 embedding 花多少 GPU 钱"**。10× 吞吐 = 覆盖 10× 用户 或 省 10× 成本——对成本敏感的 adtech 是实打实的 margin。
  *EN:* Key business context: this service's **users/s directly determines "how many users' embeddings can be refreshed per day" and "how much GPU money each embedding costs."** 10× throughput = covering 10× users or saving 10× cost — real margin for cost-sensitive adtech.
- 一个贯穿始终的**数据特性**:URL 浏览历史**长度因人而异**(data-dependent),这让 varlen attention 和 `torch.compile` 反复出问题。
  *EN:* A **data characteristic** that runs throughout: URL browsing history **varies in length per user** (data-dependent), which repeatedly caused problems for varlen attention and `torch.compile`.

---

## T — Task(目标 / Goal)

1. **关掉吞吐差距**:找出线上 23 vs benchmark 310 的差在哪,补上。
   *EN:* **Close the throughput gap**: find where the live 23 vs benchmark 310 difference comes from and fix it.
2. **消灭崩溃与 OOM**:让服务在满载下稳定不挂。
   *EN:* **Eliminate crashes and OOM**: keep the service stable and up under full load.
3. 保证优化后**输出与原路径一致**(不能为了快改变 embedding 结果)。
   *EN:* Ensure the optimized **output matches the original path** (must not change embedding results for the sake of speed).

---

## A — Action(做了什么 + 每个决策的思考与 trade-off / What was done + reasoning & trade-offs per decision)

### 决策 3.1:开 `torch.compile(dynamic=true)` + 把 micro_batch 调小 / Decision 3.1: Enable `torch.compile(dynamic=true)` + shrink micro_batch
**PR:** [science-ops#219](https://github.com/cognitiv/science-ops/pull/219)

- **发现**:线上服务在跑 **eager**(`/metadata: compile_enabled: false`),而设定预期的 benchmark 是 **compiled** ——这是 23 vs ~310 差距的一大块。
  *EN:* **Finding**: the live service was running **eager** (`/metadata: compile_enabled: false`), while the expectation-setting benchmark was **compiled** — a big chunk of the 23 vs ~310 gap.
- **选择**:开 `torch.compile` **且 `dynamic=true`**;同时 `micro_batch_size` **256 → 64**。
  *EN:* **Choice**: enable `torch.compile` **with `dynamic=true`**; and `micro_batch_size` **256 → 64**.
- **思考**:
  *EN:* **Reasoning**:
  - `dynamic=true` 是因为真实流量的 shape 一直在变(URL 历史长度不同),静态图会 **shape 一变就重编译卡顿**;dynamic 让真流量命中预编译图。
    *EN:* `dynamic=true` because real-traffic shapes constantly change (URL history lengths differ); a static graph **stalls on recompilation whenever the shape changes**; dynamic lets real traffic hit the pre-compiled graph.
  - micro_batch 从 VRAM 曲线倒推:4096 长度 × 64 行 ≈ 23.5GB / 48GB;256 行 ≈ ~94GB → **必 OOM**(如果一个请求里带了 >64 个长历史用户)。64 也落在实测最优区间。
    *EN:* micro_batch was back-derived from the VRAM curve: 4096-length × 64 rows ≈ 23.5GB / 48GB; 256 rows ≈ ~94GB → **guaranteed OOM** (if one request carries >64 long-history users). 64 also falls in the measured optimal range.
- **Trade-off**:
  - ✅ 吞吐大幅提升 + 避免大 batch OOM。
    *EN:* ✅ Big throughput gain + avoids large-batch OOM.
  - ❌ compile 引入冷启动/warmup 成本和 dynamic shape 下的重编译风险(→ 决策 3.4 专门治 warmup);micro_batch 小一点单批效率略降,但稳。
    *EN:* ❌ compile introduces cold-start/warmup cost and recompilation risk under dynamic shapes (→ Decision 3.4 specifically addresses warmup); a smaller micro_batch slightly lowers per-batch efficiency, but is stable.
  - **判断**:先拿"对齐 benchmark 配置"这块最大、最确定的收益。
    *EN:* **Verdict**: first capture the biggest, most certain win — "aligning with the benchmark config."

### 决策 3.2:证伪式 root-cause 干掉 crash loop(最能体现深度) / Decision 3.2: Falsification-style root-causing to kill the crash loop (best shows depth)
**PR:** [science-ops#220](https://github.com/cognitiv/science-ops/pull/220)(gcc)→ [#222](https://github.com/cognitiv/science-ops/pull/222)(临时关 compile 恢复服务)→ [#223](https://github.com/cognitiv/science-ops/pull/223)(真因)

- **过程(关键在于没有乱猜)**:
  *EN:* **Process (the key is he didn't guess blindly)**:
  1. build-14 崩,第一层是 `torch.compile` 需要**运行时 C 编译器**,镜像缺 gcc([#220](https://github.com/cognitiv/science-ops/pull/220))——修了但没完全好。
     *EN:* build-14 crashed; the first layer was that `torch.compile` needs a **runtime C compiler** and the image lacked gcc ([#220](https://github.com/cognitiv/science-ops/pull/220)) — fixed, but not fully resolved.
  2. 服务还在崩,一度怀疑是 compile,[#222](https://github.com/cognitiv/science-ops/pull/222) **临时关掉 compile 先恢复服务**。
     *EN:* The service still crashed; compile was briefly suspected, and [#222](https://github.com/cognitiv/science-ops/pull/222) **temporarily disabled compile to restore service first**.
  3. 但他没停在这——在 debug pod 上做**对照实验**证明:`dynamic=False` 和 `dynamic=True` 崩得一样,**连 eager 也崩**。→ 结论:**不是 compile 的锅**。
     *EN:* But he didn't stop there — on a debug pod he ran a **controlled experiment** proving `dynamic=False` and `dynamic=True` crash identically, **and eager crashes too**. → Conclusion: **not compile's fault**.
  4. 真因([#223](https://github.com/cognitiv/science-ops/pull/223)):`_warmup_batch` 造的 dummy 是 64×4096 ≈ 8.7 万个 3-token URL group;v1 encoder 对每个 URL group 跑 **varlen flash attention**,而 `_flash_attention_forward` 把序列数放进一个 **CUDA grid 维度,上限 65535**——超了就崩。
     *EN:* Root cause ([#223](https://github.com/cognitiv/science-ops/pull/223)): the dummy built by `_warmup_batch` is 64×4096 ≈ 87k 3-token URL groups; the v1 encoder runs **varlen flash attention** per URL group, and `_flash_attention_forward` places the sequence count in a **CUDA grid dimension capped at 65535** — exceed it and it crashes.
- **选择**:warmup batch **64 → 32**,`torch.compile` **保留**。
  *EN:* **Choice**: warmup batch **64 → 32**, `torch.compile` **kept**.
- **Trade-off**:
  - ✅ 一行改动解决;不用牺牲 compile 带来的吞吐。
    *EN:* ✅ A one-line fix; no need to sacrifice the throughput compile brings.
  - ❌ (#222 的临时关 compile)牺牲了性能换即时恢复服务——但这是**对的顺序**:先止血、再找真因、再无损修复。
    *EN:* ❌ (#222's temporary compile disable) sacrificed performance for immediate service restoration — but this is the **right order**: stop the bleeding first, then find the true cause, then apply a lossless fix.
  - **判断**:体现"证伪式调试"——通过对照实验排除嫌疑(gcc/compile/eager),定位到 CUDA 硬限制这个真根因。
    *EN:* **Verdict**: demonstrates "falsification-style debugging" — ruling out suspects via controlled experiments (gcc/compile/eager) to pinpoint the true root cause, a CUDA hard limit.

### 决策 3.3:显存 OOM 墙 → `expandable_segments` / Decision 3.3: GPU memory OOM wall → `expandable_segments`
**PR:** [science-ops#233](https://github.com/cognitiv/science-ops/pull/233)

- **测量到的现象**:首次满速压测(84.3 users/s = 1.76× build-15)在 170s 撞 OOM 墙:
  *EN:* **Measured symptoms**: the first full-rate load test (84.3 users/s = 1.76× build-15) hit the OOM wall at 170s:
  - 空闲显存一整天从 **32.7GB 爬到 43.8GB**(离 ~46GB 硬墙只剩 2GB)。
    *EN:* Idle GRAM crept from **32.7GB to 43.8GB** over a full day (leaving only 2GB before the ~46GB hard wall).
  - 满载下 11 个请求逐个 CUDA OOM → HTTP 500(replica 存活、负载停后自愈)。
    *EN:* At full load, 11 requests hit per-request CUDA OOM → HTTP 500 (the replica survives and self-heals once load stops).
- **根因**:默认 CUDA allocator 按**固定大小段**囤积显存,而模型的**张量 shape 从不重复**(URL 历史长度各异),导致段无法复用、空闲显存持续 ratchet 上涨。
  *EN:* **Root cause**: the default CUDA allocator hoards memory in **fixed-size segments**, but the model's **tensor shapes never repeat** (URL history lengths vary), so segments can't be reused and idle GRAM ratchets up continuously.
- **选择**:`PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`,一个环境变量。
  *EN:* **Choice**: `PYTORCH_CUDA_ALLOC_CONF=expandable_segments:True`, a single environment variable.
- **思考**:expandable_segments 让 allocator 用可扩展段管理显存,不再为每种 shape 囤固定段——正对"shape 从不重复"这个数据特性。
  *EN:* **Reasoning**: expandable_segments lets the allocator manage memory with expandable segments rather than hoarding a fixed segment per shape — directly matching the "shapes never repeat" data characteristic.
- **Trade-off**:
  - ✅ 一个 env var 解决长期 ratchet;不改模型代码。
    *EN:* ✅ One env var solves the long-term ratchet; no model code change.
  - ❌ expandable_segments 当时相对较新/有轻微管理开销,但远小于 OOM 崩的代价。
    *EN:* ❌ expandable_segments was relatively new then / has slight management overhead, but far less than the cost of OOM crashes.
  - **判断**:把"数据特性(shape 不重复)"和"allocator 行为"对上号,是这个修复的洞察所在。
    *EN:* **Verdict**: matching "the data characteristic (shapes don't repeat)" to "allocator behavior" is the insight behind this fix.

### 决策 3.4:warmup 做对(治 dynamic compile 重编译) / Decision 3.4: Warmup done right (curing dynamic-compile recompilation)
**PR:** [ML-ray#27](https://github.com/cognitiv/ML-ray/pull/27)

- **问题**:`URLHistoryEncoder` 的 whole_url 压缩器 gather 的 token-group 数是**数据依赖**的,`dynamic=False` 下每个 batch 都重编译(实测 42 次重编译)。
  *EN:* **Problem**: the number of token-groups gathered by `URLHistoryEncoder`'s whole_url compressor is **data-dependent**, so under `dynamic=False` every batch recompiles (measured: 42 recompilations).
- **选择**:`POST /warmup` API + settle-loop 预热(反复喂到编译收敛)+ dynamic compile。
  *EN:* **Choice**: a `POST /warmup` API + settle-loop warmup (repeatedly feeding until compilation converges) + dynamic compile.
- **Trade-off**:✅ 让真流量命中已编译图,避免线上重编译卡顿;❌ 服务启动多一段 warmup 时间(可接受,一次性)。
  *EN:* **Trade-off**: ✅ lets real traffic hit the compiled graph, avoiding online recompilation stalls; ❌ an extra warmup period at service startup (acceptable, one-time).

### 决策 3.5:别忘了 CPU 侧 —— lazy tokenize(33× 提速) / Decision 3.5: Don't forget the CPU side — lazy tokenize (33× speedup)
**PR:** [ML-ray#31](https://github.com/cognitiv/ML-ray/pull/31) / [science-ops#232](https://github.com/cognitiv/science-ops/pull/232)

- **洞察**:GPU 优化做得再好,如果 CPU 侧的 tokenize/packing 成了瓶颈,GPU 就在空转烧钱。实测 **tokenize 占请求时间的 38%**。
  *EN:* **Insight**: no matter how good the GPU optimization, if CPU-side tokenize/packing becomes the bottleneck, the GPU idles and burns money. Measured: **tokenize was 38% of request time**.
- **选择**:`pack_users_lazy` —— 每请求 URL memo(实测 **68% 是 batch 内重复**)+ budget 早停(**57-67% 的 URL 被 tokenize 了又丢掉**)。
  *EN:* **Choice**: `pack_users_lazy` — per-request URL memo (measured **68% are in-batch duplicates**) + budget early-stop (**57-67% of URLs were tokenized then discarded**).
- **结果**:512-user pack **4.32s → 0.13s(~33×)**,输出 **byte-identical**(无损)。
  *EN:* **Result**: a 512-user pack goes **4.32s → 0.13s (~33×)**, output **byte-identical** (lossless).
- **Trade-off**:✅ 巨大 CPU 提速且结果不变;❌ 加了 memo/早停逻辑的复杂度,但有 byte-identical 测试兜底。
  *EN:* **Trade-off**: ✅ huge CPU speedup with unchanged results; ❌ added complexity of memo/early-stop logic, but backstopped by byte-identical tests.
- **判断**:体现"端到端"视角——不是只盯 GPU,而是看**整条请求路径**哪里最贵。
  *EN:* **Verdict**: demonstrates an "end-to-end" view — not just staring at the GPU, but looking at where the **whole request path** is most expensive.

---

## R — Result(结果 / Result)

- **吞吐 ~23 → ~310 users/s(>10×)**:主要来自对齐 benchmark 配置(compile + 合适 micro_batch)。
  *EN:* **Throughput ~23 → ~310 users/s (>10×)**: mainly from aligning with the benchmark config (compile + appropriate micro_batch).
- **CUDA OOM 墙消除**:`expandable_segments` 治住了显存 ratchet。
  *EN:* **CUDA OOM wall eliminated**: `expandable_segments` cured the memory ratchet.
- **crash loop 根因定位并无损修复**:证伪掉 gcc/compile/eager,锁定 CUDA grid 上限,一行 warmup batch 修复、compile 保留。
  *EN:* **crash loop root-caused and losslessly fixed**: falsified gcc/compile/eager, locked onto the CUDA grid limit, fixed with a one-line warmup batch change, compile kept.
- **CPU tokenize 33× 提速**且输出逐字节一致。
  *EN:* **CPU tokenize 33× faster** with byte-identical output.
- 业务含义:同样 GPU 预算下,embedding 管道的用户覆盖能力提升约一个数量级,且在满载下稳定。
  *EN:* Business meaning: under the same GPU budget, the embedding pipeline's user-coverage capacity rose by roughly an order of magnitude, and is stable under full load.

---

## 决策哲学小结 / Decision philosophy

> 主题 3 的主线是 **"测量 → 证伪 → 对上数据特性 → 无损修复"**:吞吐差距先归因到可测的配置差(compile off);崩溃靠对照实验排除嫌疑找真因(CUDA grid);OOM 靠把"shape 从不重复"这个数据特性和 allocator 行为对上号;还不忘 CPU 侧的端到端视角。**每个修复都小(常常一个 env var / 一行),但背后是精确的根因定位**——这正是 ML-systems 工程师区别于"调参侠"的地方。
> *EN:* The thread of Theme 3 is **"measure → falsify → match the data characteristic → lossless fix"**: the throughput gap is first attributed to a measurable config difference (compile off); crashes are root-caused by ruling out suspects via controlled experiments (CUDA grid); OOM is solved by matching the "shapes never repeat" data characteristic to allocator behavior; and the end-to-end CPU-side view isn't forgotten. **Every fix is small (often one env var / one line), but backed by precise root-cause localization** — exactly what separates an ML-systems engineer from a "knob-twiddler."

---

## 可能的追问 & 防守要点 / Likely follow-ups & defense points

| 追问 / Follow-up | 防守要点 / Defense point |
|---|---|
| "23→310 具体哪来的?" / "Where exactly does 23→310 come from?" | 主要是线上在跑 eager 而 benchmark 是 compiled;开 dynamic compile + 合适 micro_batch 对齐,是最大一块。可诚实说这是"对齐已知最优配置",非全新发明。 / Mainly the live service was eager while the benchmark was compiled; enabling dynamic compile + appropriate micro_batch to align is the biggest piece. Honestly, this is "aligning to a known-best config," not a brand-new invention. |
| "为什么一度关掉 compile 又开回来?" / "Why disable compile then re-enable it?" | 止血优先:先关 compile 恢复服务([#222](https://github.com/cognitiv/science-ops/pull/222)),再用对照实验证明 eager 也崩、真因是 CUDA grid,于是无损修复([#223](https://github.com/cognitiv/science-ops/pull/223))、compile 保留。 / Stop the bleeding first: disable compile to restore service ([#222](https://github.com/cognitiv/science-ops/pull/222)), then use controlled experiments to show eager also crashes and the true cause is the CUDA grid, then apply a lossless fix ([#223](https://github.com/cognitiv/science-ops/pull/223)) and keep compile. |
| "expandable_segments 有副作用吗?" / "Does expandable_segments have side effects?" | 有轻微管理开销,但对"shape 从不重复导致段无法复用"这个根因是最对症的解;远小于 OOM 崩的代价。 / Slight management overhead, but it's the most targeted cure for the root cause "shapes never repeat so segments can't be reused"; far less than the cost of OOM crashes. |
| "怎么保证优化没改变 embedding?" / "How do you guarantee the optimization didn't change the embedding?" | lazy tokenize 有 byte-identical 验证;micro_batch/compile 只影响吞吐不改数值。 / lazy tokenize has byte-identical verification; micro_batch/compile only affect throughput, not values. |
| "micro_batch 为什么是 64 不是更大?" / "Why is micro_batch 64 and not larger?" | VRAM 曲线:4096×64≈23.5GB/48GB;256 行≈94GB 必 OOM;64 在实测最优区间且留安全余量。 / VRAM curve: 4096×64≈23.5GB/48GB; 256 rows≈94GB guaranteed OOM; 64 is in the measured optimal range with a safety margin. |
