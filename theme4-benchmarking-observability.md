# 主题 4:GPU 基准测试与可观测性 —— 给一类新贵资源装上仪表盘

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> 归属:tliu-cognitiv · 仓库:`ML-ray`、`science-ops` · 时间:2026-06-10(gpu-bench 最早)~ 08-13(DCGM)
> **被低估的"隐形功臣"——主题 3 的优化全靠它提供的度量。**

---

## 一句话电梯陈述

> 为公司第一类 GPU 资源建立**从模型级到服务级到运行时**的完整度量体系:`gpu-bench`(单卡基准,在服务存在之前就先造好)、`serve-bench`(端到端闭环压测)、应用级指标 + DCGM PROF 进 Datadog——让 GPU 选型有数据、优化有靶子、每一分 GPU 钱可测。

---

## S — Situation(背景)

- GPU 是集群里**单价最高的资源**,但引入之初**没有任何针对性度量**。
- 现成的 **GPU-Util 指标具有误导性**:显示 90% 可能只是在等显存,tensor core 其实闲着——它答不了"算力到底喂饱没有"。
- 要在 **T4 / L4 / L40S** 几款卡之间做选型决策,却没有可比的吞吐数据。
- 主题 3 的所有优化(23→310、OOM、CPU 瓶颈)都需要一把**可信的尺子**才能定位和验证——没有度量就是瞎调。

---

## T — Task(目标)

1. **模型级基准**:同一模型在不同 GPU 上单卡吞吐/延迟/暖机,支撑选型。
2. **服务级基准**:端到端(含 ingress、队列、GPU)真实吞吐。
3. **运行时可观测**:请求级应用指标 + 真正反映 GPU 饱和度的硬件指标,进 Datadog。
4. 全程带**成本意识**(度量本身不能太贵)。

---

## A — Action(做了什么 + 每个决策的思考与 trade-off)

### 决策 4.1:先造 `gpu-bench`,而且在服务存在之前(核心方法论)
**PR:** [ML-ray#14](https://github.com/cognitiv/ML-ray/pull/14)(2026-06-10,基准镜像)、[science-ops#190](https://github.com/cognitiv/science-ops/pull/190)/[#181](https://github.com/cognitiv/science-ops/pull/181)(Argo 编排)

- **选择**:在 embedding 服务还没上线前(06-10),就先做一个**模型无关的单卡推理基准** `gpu-bench`,打成 Docker 镜像。
- **它测什么**:吞吐、warmup / time-to-servable、**CPU-vs-GPU 时间拆分**、per-slice 遥测、parity。每个 `(bucket L × batch b)` 跑 `k` 次冷启动 trial,**用真实 URL 重组**成长度 ≈ L 的用户(保留数据依赖的 URL gather),warmup 与推理**不相交**,并**清空 Inductor 缓存**做真正的冷 `torch.compile`(`inference_mode`)。
- **Argo 编排**([#190](https://github.com/cognitiv/science-ops/pull/190)):跑在 GPU NodePool 上,**pin `.xlarge`** 让 CPU 核数恒定、GPU 成为唯一变量;GPU 型号用 `instance_family` 参数选(`g4dn`=T4 / `g6`=L4 / `g6e`=L40S);整个 run-config 用 `config_json` 参数经 raw artifact 写进 `/plans/plan.json`——**换 plan 不用重构镜像**。
- **思考**:"先建度量尺、再照着优化" 是整段工作的方法论基石。而且刻意用**真实 URL** 而非合成数据,是因为模型对**数据依赖的历史长度**极敏感(见主题 3),合成数据测不出真实行为。
- **Trade-off**:
  - ✅ 主题 3 的所有数字(users/s、VRAM 曲线、CPU/GPU 拆分)都来自它;选型有据。
  - ✅ pin `.xlarge` 控制变量,让不同卡的对比公平。
  - ❌ 在服务产出价值之前先投入造工具,短期看"没交付"。
  - **判断**:**measure before optimize**——没有这把尺,主题 3 就是瞎调。这是它含金量的来源。

### 决策 4.2:`serve-bench` —— 端到端闭环压测
**PR:** [ML-ray#32](https://github.com/cognitiv/ML-ray/pull/32)

- **选择**:再做一个**服务级**闭环压测客户端,打真实 endpoint(`{"input": [[urls...]]}` 契约),用**真实 user-urls parquet shard** 驱动。
- **协议**:每个 (batch × concurrency) cell,一个闭环(始终 N 个请求在飞):先 `--warm-frac`(默认 20%)不计量地把服务喂饱,再计量剩余请求。
- **思考**:gpu-bench 测的是**单卡模型级**吞吐;但线上真实吞吐还包含 ingress、admission 队列、Serve 调度。serve-bench 测的是**整条服务链**——两者互补,定位瓶颈在模型还是在服务栈。
- **Trade-off**:✅ 端到端真实数字(主题 3 的 84.3 users/s 满速压测就来自它);❌ 又一个工具要维护,但覆盖了 gpu-bench 测不到的服务层。

### 决策 4.3:应用级请求指标(带契约测试)
**PR:** [ML-ray#31](https://github.com/cognitiv/ML-ray/pull/31)(指标契约)、[science-ops#234](https://github.com/cognitiv/science-ops/pull/234)(统一 tag)、[#232](https://github.com/cognitiv/science-ops/pull/232)

- **选择**:请求级应用指标经 Ray 的 per-node Prometheus 端点(`:8080/metrics`)导出为 `ray_audience_embedding_*`,由 Datadog `ray` check 采集;并给三类 pod 打**统一 service/env/pod tag** 支撑仪表盘按维度过滤。
- **关键细节**:指标契约声明在 `observability/schema.py`,并用**契约测试 pin 住**(`test_metric_contract`)——防止指标名/维度漂移把仪表盘搞坏。
- **Trade-off**:✅ 仪表盘维度稳定、可按 service/env/pod 切;❌ 契约测试是维护负担,但换来可观测面的稳定性。

### 决策 4.4:DCGM PROF 硬件指标 —— 但做成可开关
**PR:** [science-ops#274](https://github.com/cognitiv/science-ops/pull/274)

- **选择**:启用 **dcgm-exporter**,采集 GPU-Util 答不了的 **PROF 指标**:`sm_active`、`sm_occupancy`、`pipe.tensor_active`、`dram.active`——这些才能回答 SM 饱和度 / 显存带宽 / tensor core 是否喂饱。
- **成本意识(关键 trade-off)**:PROF 计数**本身消耗约 1-2% GPU 性能**,所以做成 **per-env `enable_dcgm_exporter` 开关(默认 off)**,只在**调优窗口**开,平时关。用 conditional helm overlay 保证 prod values byte-identical。
- **思考**:可观测性不是越多越好——观测一个贵资源本身也要花这个资源的钱,所以要能按需开关。
- **Trade-off**:
  - ✅ 需要时能看到真实 GPU 饱和度(而非误导性的 GPU-Util);
  - ❌ 开着有 1-2% 性能损耗 → 做成开关,把"深度观测"和"日常低开销"两个诉求都满足。

---

## R — Result(结果)

- **建成三层 GPU 度量体系**:模型级(`gpu-bench`)、服务级(`serve-bench`)、运行时(应用指标 + DCGM PROF → Datadog)。
- **让 GPU 选型可数据化**:同一 embedding 模型在 T4/L4/L40S 上每美元吞吐可比。
- **让主题 3 的每一步优化都有靶子和验证**:23→310、OOM ratchet、CPU tokenize 33× 全部由这套度量捕捉和确认。
- **度量本身成本可控**:DCGM PROF 做成按需开关,不为观测常态化牺牲 1-2% 算力。

---

## 决策哲学小结

> 主题 4 的主线是 **"先量后调,且量得对、量得省"**:gpu-bench 在服务之前就造好(measure before optimize)、用真实 URL 而非合成数据(对上模型的数据敏感性)、单卡与端到端两层互补、硬件深度指标做成按需开关(观测贵资源也要省)。它表面是"辅助工作",实则是主题 3 一切优化的**前提和裁判**——没有它,那些漂亮的吞吐数字无从谈起,也无法取信。

---

## 可能的追问 & 防守要点

| 追问 | 防守要点 |
|---|---|
| "为什么在服务之前就做 benchmark?" | measure before optimize:先有可信的尺,主题 3 的优化才有靶子和验证;否则是瞎调。gpu-bench 06-10 就存在,早于服务。 |
| "gpu-bench 和 serve-bench 有啥区别?" | gpu-bench 测单卡模型级吞吐(控制变量、选型用);serve-bench 测端到端服务链(含 ingress/队列/调度)。互补,用来判断瓶颈在模型还是服务栈。 |
| "为什么不用 GPU-Util 就好?" | GPU-Util 会误导(等显存也算 100%);要看 tensor core 是否真喂饱得用 DCGM PROF 的 sm_active/pipe.tensor_active。 |
| "DCGM 为什么默认关?" | PROF 计数本身耗约 1-2% GPU 性能;观测贵资源也要省钱,所以做成只在调优窗口开的开关。 |
| "为什么用真实 URL 不用合成数据?" | 模型对数据依赖的历史长度极敏感(varlen attention / dynamic compile),合成数据测不出真实的 gather 行为和吞吐。 |
