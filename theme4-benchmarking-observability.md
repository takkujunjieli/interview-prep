# 主题 4:GPU 基准测试与可观测性 —— 给一类新贵资源装上仪表盘 / Theme 4: GPU Benchmarking & Observability — Instrumenting a New, Expensive Resource Class

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> *EN:* Interview narrative doc · STAR structure · focused on "the reasoning and trade-offs behind each decision"
> 归属:tliu-cognitiv · 仓库:`ML-ray`、`science-ops` · 时间:2026-06-10(gpu-bench 最早)~ 08-13(DCGM)
> *EN:* Owner: tliu-cognitiv · Repos: `ML-ray`, `science-ops` · Time: 2026-06-10 (gpu-bench earliest) ~ 08-13 (DCGM)
> **被低估的"隐形功臣"——主题 3 的优化全靠它提供的度量。**
> *EN:* **The underrated "invisible hero" — Theme 3's optimizations rely entirely on the measurements it provides.**

---

## 一句话电梯陈述 / One-line elevator pitch

> 为公司第一类 GPU 资源建立**从模型级到服务级到运行时**的完整度量体系:`gpu-bench`(单卡基准,在服务存在之前就先造好)、`serve-bench`(端到端闭环压测)、应用级指标 + DCGM PROF 进 Datadog——让 GPU 选型有数据、优化有靶子、每一分 GPU 钱可测。
> *EN:* Built a complete measurement system for the company's first GPU resource class, **from model level to service level to runtime**: `gpu-bench` (single-GPU benchmark, built before the service even existed), `serve-bench` (end-to-end closed-loop load test), application-level metrics + DCGM PROF into Datadog — giving GPU instance selection data, optimization a target, and making every GPU dollar measurable.

---

## S — Situation(背景 / Background)

- GPU 是集群里**单价最高的资源**,但引入之初**没有任何针对性度量**。
  *EN:* GPU is the **most expensive resource per unit** in the cluster, but at introduction there was **no targeted measurement at all**.
- 现成的 **GPU-Util 指标具有误导性**:显示 90% 可能只是在等显存,tensor core 其实闲着——它答不了"算力到底喂饱没有"。
  *EN:* The off-the-shelf **GPU-Util metric is misleading**: showing 90% may just mean waiting on memory while tensor cores sit idle — it can't answer "is the compute actually saturated."
- 要在 **T4 / L4 / L40S** 几款卡之间做选型决策,却没有可比的吞吐数据。
  *EN:* To make an instance-selection decision among **T4 / L4 / L40S**, there was no comparable throughput data.
- 主题 3 的所有优化(23→310、OOM、CPU 瓶颈)都需要一把**可信的尺子**才能定位和验证——没有度量就是瞎调。
  *EN:* All of Theme 3's optimizations (23→310, OOM, CPU bottleneck) need a **trustworthy ruler** to locate and verify — without measurement it's blind tuning.

---

## T — Task(目标 / Goal)

1. **模型级基准**:同一模型在不同 GPU 上单卡吞吐/延迟/暖机,支撑选型。
   *EN:* **Model-level benchmark**: the same model's single-GPU throughput/latency/warmup across different GPUs, to support instance selection.
2. **服务级基准**:端到端(含 ingress、队列、GPU)真实吞吐。
   *EN:* **Service-level benchmark**: end-to-end (including ingress, queue, GPU) real throughput.
3. **运行时可观测**:请求级应用指标 + 真正反映 GPU 饱和度的硬件指标,进 Datadog。
   *EN:* **Runtime observability**: per-request application metrics + hardware metrics that truly reflect GPU saturation, into Datadog.
4. 全程带**成本意识**(度量本身不能太贵)。
   *EN:* Throughout, keep **cost awareness** (the measurement itself must not be too expensive).

---

## A — Action(做了什么 + 每个决策的思考与 trade-off / What was done + reasoning & trade-offs per decision)

### 决策 4.1:先造 `gpu-bench`,而且在服务存在之前(核心方法论) / Decision 4.1: Build `gpu-bench` first, before the service even exists (core methodology)
**PR:** [ML-ray#14](https://github.com/cognitiv/ML-ray/pull/14)(2026-06-10,基准镜像)、[science-ops#190](https://github.com/cognitiv/science-ops/pull/190)/[#181](https://github.com/cognitiv/science-ops/pull/181)(Argo 编排)

- **选择**:在 embedding 服务还没上线前(06-10),就先做一个**模型无关的单卡推理基准** `gpu-bench`,打成 Docker 镜像。
  *EN:* **Choice**: before the embedding service went live (06-10), first build a **model-agnostic single-GPU inference benchmark** `gpu-bench`, packaged as a Docker image.
- **它测什么**:吞吐、warmup / time-to-servable、**CPU-vs-GPU 时间拆分**、per-slice 遥测、parity。每个 `(bucket L × batch b)` 跑 `k` 次冷启动 trial,**用真实 URL 重组**成长度 ≈ L 的用户(保留数据依赖的 URL gather),warmup 与推理**不相交**,并**清空 Inductor 缓存**做真正的冷 `torch.compile`(`inference_mode`)。
  *EN:* **What it measures**: throughput, warmup / time-to-servable, **CPU-vs-GPU time split**, per-slice telemetry, parity. For each `(bucket L × batch b)` it runs `k` cold-start trials, **recombining real URLs** into users of length ≈ L (preserving the data-dependent URL gather), keeps warmup and inference **disjoint**, and **wipes the Inductor cache** for a truly cold `torch.compile` (`inference_mode`).
- **Argo 编排**([#190](https://github.com/cognitiv/science-ops/pull/190)):跑在 GPU NodePool 上,**pin `.xlarge`** 让 CPU 核数恒定、GPU 成为唯一变量;GPU 型号用 `instance_family` 参数选(`g4dn`=T4 / `g6`=L4 / `g6e`=L40S);整个 run-config 用 `config_json` 参数经 raw artifact 写进 `/plans/plan.json`——**换 plan 不用重构镜像**。
  *EN:* **Argo orchestration** ([#190](https://github.com/cognitiv/science-ops/pull/190)): runs on the GPU NodePool, **pins `.xlarge`** to hold CPU core count constant and make GPU the only variable; the GPU model is chosen via the `instance_family` parameter (`g4dn`=T4 / `g6`=L4 / `g6e`=L40S); the whole run-config is written to `/plans/plan.json` via a raw artifact through the `config_json` parameter — **changing the plan requires no image rebuild**.
- **思考**:"先建度量尺、再照着优化" 是整段工作的方法论基石。而且刻意用**真实 URL** 而非合成数据,是因为模型对**数据依赖的历史长度**极敏感(见主题 3),合成数据测不出真实行为。
  *EN:* **Reasoning**: "build the measuring ruler first, then optimize against it" is the methodological cornerstone of the whole work. And deliberately using **real URLs** rather than synthetic data, because the model is extremely sensitive to **data-dependent history length** (see Theme 3); synthetic data can't measure the real behavior.
- **Trade-off**:
  - ✅ 主题 3 的所有数字(users/s、VRAM 曲线、CPU/GPU 拆分)都来自它;选型有据。
    *EN:* ✅ All of Theme 3's numbers (users/s, VRAM curves, CPU/GPU split) come from it; instance selection is grounded.
  - ✅ pin `.xlarge` 控制变量,让不同卡的对比公平。
    *EN:* ✅ Pinning `.xlarge` controls the variable, making cross-card comparison fair.
  - ❌ 在服务产出价值之前先投入造工具,短期看"没交付"。
    *EN:* ❌ Investing in tooling before the service delivers value looks like "no delivery" in the short term.
  - **判断**:**measure before optimize**——没有这把尺,主题 3 就是瞎调。这是它含金量的来源。
    *EN:* **Verdict**: **measure before optimize** — without this ruler, Theme 3 is blind tuning. This is the source of its value.

### 决策 4.2:`serve-bench` —— 端到端闭环压测 / Decision 4.2: `serve-bench` — end-to-end closed-loop load test
**PR:** [ML-ray#32](https://github.com/cognitiv/ML-ray/pull/32)

- **选择**:再做一个**服务级**闭环压测客户端,打真实 endpoint(`{"input": [[urls...]]}` 契约),用**真实 user-urls parquet shard** 驱动。
  *EN:* **Choice**: build another **service-level** closed-loop load-test client hitting the real endpoint (`{"input": [[urls...]]}` contract), driven by a **real user-urls parquet shard**.
- **协议**:每个 (batch × concurrency) cell,一个闭环(始终 N 个请求在飞):先 `--warm-frac`(默认 20%)不计量地把服务喂饱,再计量剩余请求。
  *EN:* **Protocol**: for each (batch × concurrency) cell, one closed loop (always N requests in flight): first `--warm-frac` (default 20%) saturates the service unmeasured, then the remaining requests are measured.
- **思考**:gpu-bench 测的是**单卡模型级**吞吐;但线上真实吞吐还包含 ingress、admission 队列、Serve 调度。serve-bench 测的是**整条服务链**——两者互补,定位瓶颈在模型还是在服务栈。
  *EN:* **Reasoning**: gpu-bench measures **single-GPU model-level** throughput; but real online throughput also includes ingress, the admission queue, and Serve scheduling. serve-bench measures the **whole service chain** — the two are complementary, locating whether the bottleneck is in the model or the service stack.
- **Trade-off**:✅ 端到端真实数字(主题 3 的 84.3 users/s 满速压测就来自它);❌ 又一个工具要维护,但覆盖了 gpu-bench 测不到的服务层。
  *EN:* **Trade-off**: ✅ end-to-end real numbers (Theme 3's 84.3 users/s full-rate test came from it); ❌ another tool to maintain, but it covers the service layer gpu-bench can't measure.

### 决策 4.3:应用级请求指标(带契约测试) / Decision 4.3: Application-level request metrics (with a contract test)
**PR:** [ML-ray#31](https://github.com/cognitiv/ML-ray/pull/31)(指标契约)、[science-ops#234](https://github.com/cognitiv/science-ops/pull/234)(统一 tag)、[#232](https://github.com/cognitiv/science-ops/pull/232)

- **选择**:请求级应用指标经 Ray 的 per-node Prometheus 端点(`:8080/metrics`)导出为 `ray_audience_embedding_*`,由 Datadog `ray` check 采集;并给三类 pod 打**统一 service/env/pod tag** 支撑仪表盘按维度过滤。
  *EN:* **Choice**: per-request application metrics are exported as `ray_audience_embedding_*` via Ray's per-node Prometheus endpoint (`:8080/metrics`), collected by the Datadog `ray` check; and all three pod types get **unified service/env/pod tags** to support dashboard filtering by dimension.
- **关键细节**:指标契约声明在 `observability/schema.py`,并用**契约测试 pin 住**(`test_metric_contract`)——防止指标名/维度漂移把仪表盘搞坏。
  *EN:* **Key detail**: the metric contract is declared in `observability/schema.py` and **pinned by a contract test** (`test_metric_contract`) — preventing metric-name/dimension drift from breaking dashboards.
- **Trade-off**:✅ 仪表盘维度稳定、可按 service/env/pod 切;❌ 契约测试是维护负担,但换来可观测面的稳定性。
  *EN:* **Trade-off**: ✅ dashboard dimensions are stable and sliceable by service/env/pod; ❌ the contract test is a maintenance burden, but buys observability-surface stability.

### 决策 4.4:DCGM PROF 硬件指标 —— 但做成可开关 / Decision 4.4: DCGM PROF hardware metrics — but made toggleable
**PR:** [science-ops#274](https://github.com/cognitiv/science-ops/pull/274)

- **选择**:启用 **dcgm-exporter**,采集 GPU-Util 答不了的 **PROF 指标**:`sm_active`、`sm_occupancy`、`pipe.tensor_active`、`dram.active`——这些才能回答 SM 饱和度 / 显存带宽 / tensor core 是否喂饱。
  *EN:* **Choice**: enable **dcgm-exporter** to collect **PROF metrics** GPU-Util can't answer: `sm_active`, `sm_occupancy`, `pipe.tensor_active`, `dram.active` — these can answer SM saturation / memory bandwidth / whether tensor cores are fed.
- **成本意识(关键 trade-off)**:PROF 计数**本身消耗约 1-2% GPU 性能**,所以做成 **per-env `enable_dcgm_exporter` 开关(默认 off)**,只在**调优窗口**开,平时关。用 conditional helm overlay 保证 prod values byte-identical。
  *EN:* **Cost awareness (key trade-off)**: PROF counting **itself costs ~1-2% GPU performance**, so it's made a **per-env `enable_dcgm_exporter` toggle (default off)**, on only during **tuning windows**, off otherwise. A conditional helm overlay ensures prod values are byte-identical.
- **思考**:可观测性不是越多越好——观测一个贵资源本身也要花这个资源的钱,所以要能按需开关。
  *EN:* **Reasoning**: more observability isn't always better — observing an expensive resource itself costs that resource's money, so it must be toggleable on demand.
- **Trade-off**:
  - ✅ 需要时能看到真实 GPU 饱和度(而非误导性的 GPU-Util);
    *EN:* ✅ When needed, you can see true GPU saturation (rather than misleading GPU-Util);
  - ❌ 开着有 1-2% 性能损耗 → 做成开关,把"深度观测"和"日常低开销"两个诉求都满足。
    *EN:* ❌ Leaving it on costs 1-2% performance → making it a toggle satisfies both "deep observation" and "low daily overhead."

---

## R — Result(结果 / Result)

- **建成三层 GPU 度量体系**:模型级(`gpu-bench`)、服务级(`serve-bench`)、运行时(应用指标 + DCGM PROF → Datadog)。
  *EN:* **Built a three-layer GPU measurement system**: model level (`gpu-bench`), service level (`serve-bench`), runtime (application metrics + DCGM PROF → Datadog).
- **让 GPU 选型可数据化**:同一 embedding 模型在 T4/L4/L40S 上每美元吞吐可比。
  *EN:* **Made GPU instance selection data-driven**: the same embedding model's throughput-per-dollar is comparable across T4/L4/L40S.
- **让主题 3 的每一步优化都有靶子和验证**:23→310、OOM ratchet、CPU tokenize 33× 全部由这套度量捕捉和确认。
  *EN:* **Gave every step of Theme 3 a target and verification**: 23→310, the OOM ratchet, and the CPU tokenize 33× were all captured and confirmed by this measurement system.
- **度量本身成本可控**:DCGM PROF 做成按需开关,不为观测常态化牺牲 1-2% 算力。
  *EN:* **The measurement itself is cost-controlled**: DCGM PROF is an on-demand toggle, not sacrificing 1-2% compute for always-on observation.

---

## 决策哲学小结 / Decision philosophy

> 主题 4 的主线是 **"先量后调,且量得对、量得省"**:gpu-bench 在服务之前就造好(measure before optimize)、用真实 URL 而非合成数据(对上模型的数据敏感性)、单卡与端到端两层互补、硬件深度指标做成按需开关(观测贵资源也要省)。它表面是"辅助工作",实则是主题 3 一切优化的**前提和裁判**——没有它,那些漂亮的吞吐数字无从谈起,也无法取信。
> *EN:* The thread of Theme 4 is **"measure before tuning, and measure correctly and cheaply"**: gpu-bench built before the service (measure before optimize), using real URLs not synthetic data (matching the model's data sensitivity), single-GPU and end-to-end layers complementing each other, deep hardware metrics made on-demand toggles (observing an expensive resource must also be frugal). It looks like "supporting work," but is actually the **prerequisite and referee** for all of Theme 3's optimizations — without it, those nice throughput numbers couldn't exist, nor be trusted.

---

## 可能的追问 & 防守要点 / Likely follow-ups & defense points

| 追问 / Follow-up | 防守要点 / Defense point |
|---|---|
| "为什么在服务之前就做 benchmark?" / "Why build the benchmark before the service?" | measure before optimize:先有可信的尺,主题 3 的优化才有靶子和验证;否则是瞎调。gpu-bench 06-10 就存在,早于服务。 / measure before optimize: with a trustworthy ruler first, Theme 3's optimizations have a target and verification; otherwise it's blind tuning. gpu-bench existed on 06-10, before the service. |
| "gpu-bench 和 serve-bench 有啥区别?" / "What's the difference between gpu-bench and serve-bench?" | gpu-bench 测单卡模型级吞吐(控制变量、选型用);serve-bench 测端到端服务链(含 ingress/队列/调度)。互补,用来判断瓶颈在模型还是服务栈。 / gpu-bench measures single-GPU model-level throughput (controlled variables, for instance selection); serve-bench measures the end-to-end service chain (incl. ingress/queue/scheduling). Complementary, used to judge whether the bottleneck is in the model or the service stack. |
| "为什么不用 GPU-Util 就好?" / "Why not just use GPU-Util?" | GPU-Util 会误导(等显存也算 100%);要看 tensor core 是否真喂饱得用 DCGM PROF 的 sm_active/pipe.tensor_active。 / GPU-Util is misleading (waiting on memory also reads 100%); to see whether tensor cores are truly fed you need DCGM PROF's sm_active/pipe.tensor_active. |
| "DCGM 为什么默认关?" / "Why is DCGM off by default?" | PROF 计数本身耗约 1-2% GPU 性能;观测贵资源也要省钱,所以做成只在调优窗口开的开关。 / PROF counting itself costs ~1-2% GPU performance; observing an expensive resource must also save money, so it's a toggle on only during tuning windows. |
| "为什么用真实 URL 不用合成数据?" / "Why use real URLs instead of synthetic data?" | 模型对数据依赖的历史长度极敏感(varlen attention / dynamic compile),合成数据测不出真实的 gather 行为和吞吐。 / The model is extremely sensitive to data-dependent history length (varlen attention / dynamic compile); synthetic data can't measure the real gather behavior and throughput. |
