# GPU 推理基础设施 —— 面试速览(README / index)

> `audience-embedding` 项目:在 EKS 上从零引入 GPU,并把用户旅程 embedding 生成做成高吞吐、弹性、可观测、成本受控的生产推理服务。
> 归属:tliu-cognitiv · 仓库:`science-ops` / `ML-ray` · 时间:2026-06 ~ 08

---

## 一分钟背景(业务落点)

Cognitiv 是深度学习广告平台(DLAP / DSP)。护城河是用 **LLM embedding** 理解每个页面和用户,把向量**缓存进 feature store**,让实时出价和 AudienceGPT 微秒级查表——**绝不在竞价热路径调 LLM**。

`audience-embedding` 就是**生产"用户旅程 embedding"的发动机**:输入用户 URL 浏览历史 → transformer encoder → 输出表示其意图的向量,喂给 **AudienceGPT / feature store**。它是公司在 EKS 上的**第一块 GPU 足迹**——所以这四个主题合起来是"**在一个没跑过 GPU、成本敏感的组织里,负责任地引入并压榨一类新资源**"。

---

## 四个主题(含链接 + 一句话 + 含金量)

| # | 主题 | 一句话 | 含金量 |
|---|---|---|---|
| 1 | [GPU 基础设施](theme1-gpu-infrastructure.md) | 把纯 CPU 集群改造成能**安全、成本受控**跑 GPU 的平台(NodePool + 三重门禁 + GPU Operator + 容量兜底) | ★★☆☆ 地基,较标准 |
| 2 | [Ray Serve 部署](theme2-ray-serve-deployment.md) | 用 **mock-first** 把 embedding 模型做成弹性伸缩、零停机、拿不到卡也不崩的生产服务 | ★★★☆ 扎实工程 |
| 3 | [GPU 推理优化](theme3-gpu-inference-optimization.md) | 吞吐 **23 → ~310 users/s(>10×)**,证伪式 root-cause 干掉 CUDA 崩溃 / OOM / CPU 瓶颈 | ★★★★ **皇冠明珠** |
| 4 | [基准 & 可观测](theme4-benchmarking-observability.md) | 先造 `gpu-bench`(早于服务)+ serve-bench + DCGM PROF,让优化有靶子、选型有数据 | ★★★★ **被低估的裁判** |

> **含金量结论**:主题 3 最硬(稀缺的 ML-systems 深度 + 量化 impact),但它的每个数字都靠主题 4 的度量支撑——**面试应把 3+4 绑在一起讲**:"我先建了度量体系,才敢也才能优化。"

---

## 时间线:一条 "地基 → 部署 → 优化 → 加固" 的成熟度弧线

```
06-08 ┃ 主题1  GPU NodePool / EC2NodeClass / GPU Operator      ← 打地基
06-10 ┃ 主题4  gpu-bench 先造好(早于服务!)                    ← 先建尺子
06-18 ┃ 主题2  Ray Serve 先用 mock 跑通伸缩链
06-24 ┃ 主题2  切真模型(tokenizer→encoder 分层)
06-30 ┃ 主题2  上 g6e GPU + Terraform 模块化 + dev 生产化
07-06 ┃ 主题3  ★救火周★ compile / gcc / CUDA grid / OOM 一周内密集修
07-13 ┃ 主题4+2 可观测(Datadog/DCGM) + v2 模型 + prod 全量上线
08-13 ┃ 主题3+4+1 加固:fallback 机型 / DCGM PROF / autoscaler→Karpenter
08-25 ┃ 主题2  v3 模型(adv-eval AUC 0.816)
```

两个可讲的细节:
- **主题 4 的种子(gpu-bench)在最早期就埋下** → 体现 "measure before optimize"。
- **主题 3 高度集中在 07-06 那一周** → prod 压测终于喂满服务,各种 GPU 墙集中爆发并被逐一击破;PR 密度本身就是技术深度的证据。

---

## 贯穿四主题的技术主线(回扣点)

一个**数据特性**串起了大半工作,面试可反复回扣:

> **URL 浏览历史的长度因人而异(data-dependent)** —— 这一个特性同时导致:
> - 主题 3:varlen attention 撞 CUDA grid 上限([#223](https://github.com/cognitiv/science-ops/pull/223))
> - 主题 3:张量 shape 从不重复 → allocator 囤段 → 显存 OOM ratchet([#233](https://github.com/cognitiv/science-ops/pull/233))
> - 主题 3:`torch.compile` 动态 shape 反复重编译([ML-ray#27](https://github.com/cognitiv/ML-ray/pull/27))
> - 主题 4:benchmark 必须用**真实 URL 重组**而非合成数据([ML-ray#14](https://github.com/cognitiv/ML-ray/pull/14))

另一条主线是**成本意识**贯穿始终:三重门禁 + 4 卡配额(主题 1)、多机型兜底牺牲性能换可用(1/2)、DCGM 做成可开关不常态化耗算力(主题 4)、10× 吞吐直接=10× 用户覆盖或省钱(主题 3)。

**一个诚实的张力点**(HM 爱问):主题 1 追求**多 AZ / 多机型兜底**保容量,主题 2 却要**钉死 AZ / 钉死 Ada Lovelace 机型**保对外可达和 bf16 正确性——两者有张力,靠"在允许的 AZ 内用 fallback 机型"来平衡。能主动讲出这个权衡,最显成熟。

---

## 建议的面试叙述顺序

1. **开场定位**(30 秒):业务背景 + "这是公司第一块 GPU,我从底座做到 prod 高吞吐服务"。
2. **主线讲 3 + 4**(重点):先说主题 4 的 "我先造了 gpu-bench 才敢优化",再进主题 3 的 23→310 和证伪式 OOM/crash 定位。
3. **补广度 1 + 2**:用主题 1 的成本护栏、主题 2 的 mock-first 展示"我不只会调优,也会负责任地搭地基和上生产"。
4. **收尾**:回扣"数据依赖的 URL 历史长度"这条技术主线 + 成本意识,证明四件事是一个系统而非散活。

---

## 文件清单

- [theme1-gpu-infrastructure.md](theme1-gpu-infrastructure.md)
- [theme2-ray-serve-deployment.md](theme2-ray-serve-deployment.md)
- [theme3-gpu-inference-optimization.md](theme3-gpu-inference-optimization.md)
- [theme4-benchmarking-observability.md](theme4-benchmarking-observability.md)

> ⚠️ **如实提醒**:各主题文档里的"思考 / trade-off / 判断"是从 PR body **合理推断**的动机,不是 tliu 的原话。面试前请核对推断成分较重的点(尤其主题 3 的 23→310 归因拆分、主题 4 gpu-bench 的"选型用途"声称),避免被追问时和事实对不上。
