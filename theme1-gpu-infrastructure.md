# 主题 1:在 EKS 上从零引入 GPU 推理基础设施 / Theme 1: Bootstrapping GPU Inference Infrastructure on EKS from Scratch

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> *EN:* Interview narrative doc · STAR structure · focused on "the reasoning and trade-offs behind each decision"
> 归属:tliu-cognitiv · 仓库:`science-ops`、`ML-ray` · 时间:2026-06 起
> *EN:* Owner: tliu-cognitiv · Repos: `science-ops`, `ML-ray` · Started: 2026-06

---

## 一句话电梯陈述 / One-line elevator pitch

> 把一个纯 CPU、由 Karpenter 自动扩容的 EKS 集群,改造成能**安全、成本受控地**运行 GPU 推理的平台——这是公司在 Kubernetes 上的**第一块 GPU 足迹**,为后续的 `audience-embedding`(用户旅程 embedding 生成)服务提供物理地基。
> *EN:* Transformed a pure-CPU, Karpenter-autoscaled EKS cluster into a platform that can run GPU inference **safely and with cost control** — this is the company's **first GPU footprint on Kubernetes**, providing the physical foundation for the later `audience-embedding` (user-journey embedding generation) service.

---

## S — Situation(背景 / Background)

### 业务背景 / Business context
Cognitiv 是一个 DSP(深度学习广告平台,DLAP)。平台的核心护城河是:用 LLM 派生的 **embedding** 理解每个页面和用户(维护 50 亿+ URL embedding、每天为数亿用户刷新旅程 embedding),把这些向量**缓存进 feature store**,让实时出价和 AudienceGPT 微秒级查表使用——**绝不在竞价热路径里真的调用 LLM/大模型**。

*EN:* Cognitiv is a DSP (Deep Learning Advertising Platform, DLAP). The platform's core moat is: use LLM-derived **embeddings** to understand every page and user (maintaining 5B+ URL embeddings, refreshing journey embeddings for hundreds of millions of users daily), **cache these vectors in the feature store**, and let real-time bidding and AudienceGPT do microsecond-level lookups — **never actually calling an LLM on the bidding hot path**.

### 技术现状(痛点) / Technical status quo (pain points)
- 整个 ML infra 历史上是 **CPU** 的:特征生成走 Spark / Ray on CPU。
  *EN:* The entire ML infra was historically **CPU**-based: feature generation ran on Spark / Ray on CPU.
- 一旦要把 **transformer embedding 产品化**,CPU 推理吞吐不够、成本不划算——必须引入 **GPU 推理**。
  *EN:* Once **transformer embeddings needed to be productionized**, CPU inference throughput was insufficient and cost-inefficient — **GPU inference** had to be introduced.
- 但集群此前**从未跑过 GPU**:没有 GPU 节点池、没有 device plugin、没有 GPU 监控、没有成本护栏。
  *EN:* But the cluster had **never run GPU** before: no GPU node pool, no device plugin, no GPU monitoring, no cost guardrails.
- GPU 是集群里**单价最高的资源**(L40S/g6e 按需每小时数美元),在一个成本敏感的 adtech 公司里,"随便开卡"是不可接受的。
  *EN:* GPU is the **most expensive resource per unit** in the cluster (L40S/g6e on-demand costs several dollars per hour); in a cost-sensitive adtech company, "spinning up GPUs casually" is unacceptable.

### 核心矛盾 / Core tension
> 既要**快速让 embedding 服务能跑在 GPU 上**,又要保证这类全新的贵资源**不被误用、开销有硬上限、且在 AWS GPU 供应紧张的现实下不掉链子**。
> *EN:* We needed to **quickly get the embedding service running on GPU**, while ensuring this brand-new, expensive resource class **is not misused, has a hard cost ceiling, and stays reliable amid tight AWS GPU supply**.

---

## T — Task(目标 / Goal)

补齐"让一个纯 CPU 集群能安全运行 GPU 工作负载"所缺的**四块拼图**:

*EN:* Fill in the **four missing puzzle pieces** needed to let a pure-CPU cluster safely run GPU workloads:

1. **能开出 GPU 机器** —— Karpenter 层的 provisioning 能力。
   *EN:* **Able to launch GPU machines** — provisioning capability at the Karpenter layer.
2. **只让授权负载安全地用、且成本有硬上限** —— 多重调度门禁。
   *EN:* **Only authorized workloads can use them safely, with a hard cost ceiling** — multi-layered scheduling gates.
3. **让 k8s "看见" GPU** —— device plugin / GPU Operator。
   *EN:* **Make k8s "see" the GPU** — device plugin / GPU Operator.
4. **在真实世界(容量紧张)不掉链子,并复制到 prod** —— 容量兜底 + 环境对齐。
   *EN:* **Stay reliable in the real world (tight capacity) and replicate to prod** — capacity fallback + environment alignment.

约束 / Constraints:
- **dev 先行、prod 后跟**:所有东西先在 dev 验证,prod 只接受被验证过的配置。
  *EN:* **dev first, prod follows**: everything is validated in dev first; prod only accepts validated configs.
- **成本可控优先于功能齐全**:每个决策都要能回答"这会不会让 GPU 花超"。
  *EN:* **Cost control over feature completeness**: every decision must answer "could this blow up GPU spend?"

---

## A — Action(做了什么 + 每个决策的思考与 trade-off / What was done + reasoning & trade-offs per decision)

### 拼图 1:能开出 GPU 机器 —— NodePool + EC2NodeClass / Piece 1: Able to launch GPU machines — NodePool + EC2NodeClass
**PR:** [science-ops#180](https://github.com/cognitiv/science-ops/pull/180)(EC2NodeClass)、[science-ops#179](https://github.com/cognitiv/science-ops/pull/179)(GPU NodePool)

Karpenter 用两个对象描述"我能开什么机器":

*EN:* Karpenter uses two objects to describe "what machines I can launch":

- **EC2NodeClass**(AWS 层):用哪个 AMI、哪些子网、什么 IAM 角色。
  *EN:* **EC2NodeClass** (AWS layer): which AMI, which subnets, which IAM role.
- **GPU NodePool**(调度层):允许哪些机型、on-demand/spot、上限几张卡。
  *EN:* **GPU NodePool** (scheduling layer): which instance families are allowed, on-demand/spot, cap on number of GPUs.

#### 决策 1.1:驱动交给 AMI,而不是自己装 / Decision 1.1: Let the AMI provide the driver, rather than installing it ourselves
- **选择**:用 **AL2023 加速版 AMI**(预装 NVIDIA 驱动),而不是用基础 AMI + GPU Operator 自己装 driver/toolkit。
  *EN:* **Choice**: use the **AL2023 accelerated AMI** (NVIDIA driver preinstalled), rather than a base AMI + GPU Operator installing driver/toolkit ourselves.
- **思考**:driver 版本和内核、CUDA 强耦合,自己维护一层意味着每次升级都要验证兼容性。
  *EN:* **Reasoning**: driver version is tightly coupled with the kernel and CUDA; maintaining that layer ourselves means validating compatibility on every upgrade.
- **Trade-off**:
  - ✅ 少维护一层,节点启动更快(不用等 driver 编译/安装)。
    *EN:* ✅ One less layer to maintain; nodes start faster (no waiting for driver compile/install).
  - ❌ 驱动版本被 AMI 锁定,要用更新的 CUDA 特性时不够灵活。
    *EN:* ❌ The driver version is locked to the AMI, less flexible when newer CUDA features are needed.
  - **判断**:embedding 推理不需要最前沿 CUDA 特性,稳定和低维护更重要 → 选 AMI 内置。
    *EN:* **Verdict**: embedding inference doesn't need bleeding-edge CUDA features; stability and low maintenance matter more → choose the AMI-provided driver.

#### 决策 1.2:允许多机型而非钉死一款 / Decision 1.2: Allow multiple instance families rather than pinning one
- **选择**:NodePool 允许 `g4dn`(T4)/ `g6`(L4)/ `g6e`(L40S)一组机型,而不是只允许 L40S。
  *EN:* **Choice**: the NodePool allows a set of families `g4dn`(T4) / `g6`(L4) / `g6e`(L40S), not just L40S.
- **思考**:后面(拼图 4)会展开——GPU 现货供应紧张,钉死单一机型会因拿不到卡而 Pending。
  *EN:* **Reasoning**: as expanded in Piece 4 — GPU spot supply is tight; pinning a single family leaves pods Pending when that card is unavailable.
- **Trade-off**:
  - ✅ 容量弹性:一款拿不到可以降级到另一款。
    *EN:* ✅ Capacity elasticity: if one card is unavailable, fall back to another.
  - ❌ 性能不一致:T4/L4/L40S 算力差很多,调度到哪款会影响吞吐,需要下游服务能容忍。
    *EN:* ❌ Inconsistent performance: T4/L4/L40S differ greatly in compute; which one you land on affects throughput, requiring downstream services to tolerate it.
  - **判断**:可用性 > 单机型性能一致性;性能问题留给主题 3/4 的 benchmark 去量化选型。
    *EN:* **Verdict**: availability > single-family performance consistency; performance concerns are left to Themes 3/4's benchmarks to quantify instance selection.

---

### 拼图 2:防止误用 —— 三重调度门禁 + ResourceQuota / Piece 2: Prevent misuse — triple scheduling gate + ResourceQuota
**PR:** [science-ops#179](https://github.com/cognitiv/science-ops/pull/179)

GPU 一小时数美元,绝不能让普通 CPU pod 稀里糊涂调上去烧钱。设了**三把钥匙 + 一道配额**,一个 pod 必须**全部满足**才能用 GPU:

*EN:* GPU costs several dollars per hour; a regular CPU pod must never be scheduled onto it and burn money by accident. Set up **three keys + one quota**; a pod must **satisfy all of them** to use a GPU:

1. **Taint(节点上的"拒止牌")**:GPU 节点自带 `nvidia.com/gpu=true:NoSchedule`,默认**拒绝所有 pod**。
   *EN:* **Taint (the node's "keep-out sign")**: GPU nodes carry `nvidia.com/gpu=true:NoSchedule`, **rejecting all pods by default**.
2. **Toleration + nodeSelector(pod 主动举手)**:pod 必须声明容忍该 taint + `nodeSelector: {workload-type: gpu}`(我明确要 GPU 节点)。
   *EN:* **Toleration + nodeSelector (the pod raising its hand)**: the pod must declare a toleration for that taint + `nodeSelector: {workload-type: gpu}` (explicitly asking for GPU nodes).
3. **`nvidia.com/gpu` resource request(真正占卡)**:pod 声明要几张卡,device plugin 才会真的分配。
   *EN:* **`nvidia.com/gpu` resource request (actually claiming a card)**: the pod declares how many cards it wants, and only then does the device plugin actually allocate.

在这之上再加一道 **ResourceQuota**:限制**只有 `argo-workflows` 这个 namespace** 能消费 GPU,而且**全 namespace 合计上限 4 张卡**。

*EN:* On top of that, add a **ResourceQuota**: restrict that **only the `argo-workflows` namespace** can consume GPUs, and **cap the total across all namespaces at 4 cards**.

#### 决策 2.1:为什么要"三重"而不是一重 / Decision 2.1: Why "triple" rather than a single gate
- **思考**:单靠 `nvidia.com/gpu` request 也能保证只有要卡的 pod 占卡,但**防不住"误配置"**——比如有人给一个不该上 GPU 的 pod 加了 GPU request。taint 是"默认拒绝"的兜底,nodeSelector 是"显式意图"的声明,三者叠加形成**纵深防御**。
  *EN:* **Reasoning**: the `nvidia.com/gpu` request alone ensures only GPU-requesting pods claim cards, but **doesn't guard against "misconfiguration"** — e.g. someone adding a GPU request to a pod that shouldn't be on GPU. The taint is the "deny by default" backstop, the nodeSelector is the "explicit intent" declaration; stacking all three forms **defense in depth**.
- **Trade-off**:
  - ✅ 极难误用:要三把钥匙全配对才行,几乎排除"手滑烧钱"。
    *EN:* ✅ Very hard to misuse: all three keys must match, nearly eliminating "fat-finger spend."
  - ❌ 使用门槛变高:每个想用 GPU 的团队都得正确写全三样,文档/沟通成本增加(所以他配了 `gpu-instance-options.md` + README)。
    *EN:* ❌ Higher barrier to use: every team wanting GPU must correctly write all three, raising docs/communication cost (hence he provided `gpu-instance-options.md` + README).
  - **判断**:在"公司第一次上 GPU、没人有经验"的阶段,**防呆 > 便利**。
    *EN:* **Verdict**: in the "company's first GPU, nobody has experience" phase, **foolproofing > convenience**.

#### 决策 2.2:ResourceQuota 限 namespace + 限总量 / Decision 2.2: ResourceQuota limits namespace + total
- **选择**:不只限"哪个 namespace 能用",还限"全局最多 4 张卡"。
  *EN:* **Choice**: limit not only "which namespace can use it" but also "at most 4 cards globally."
- **思考**:门禁只解决"谁能用",不解决"用多少"。没有总量上限的话,一个跑飞的 autoscaling 实验能把卡开到天上。ResourceQuota 是**成本的硬天花板**——就算逻辑出 bug,账单也封顶。
  *EN:* **Reasoning**: gates only solve "who can use," not "how much." Without a total cap, a runaway autoscaling experiment could spin up cards to the sky. ResourceQuota is the **hard ceiling on cost** — even if logic has a bug, the bill is capped.
- **Trade-off**:
  - ✅ 成本炸弹半径可控:最坏情况可预测(4 卡)。
    *EN:* ✅ Cost blast radius is controlled: the worst case is predictable (4 cards).
  - ❌ 扩容需要改配置:真要跑更大规模时,得显式提额度(但这正是"想要的摩擦"——扩 GPU 应该是一个**有意识的决定**,而不是自动发生)。
    *EN:* ❌ Scaling up requires a config change: to run at larger scale, you must explicitly raise the quota (but that's exactly the "desired friction" — scaling GPU should be a **conscious decision**, not something that happens automatically).

---

### 拼图 3:让 k8s "看见" GPU —— NVIDIA GPU Operator / Piece 3: Make k8s "see" the GPU — NVIDIA GPU Operator
**PR:** [science-ops#182](https://github.com/cognitiv/science-ops/pull/182)

机器开出来了,但前面说过 k8s 不认识卡。GPU Operator 里的 **device-plugin** 在每个 GPU 节点上跑,**发现卡并向 k8s 上报 `nvidia.com/gpu`**,k8s 才把 GPU 当成可调度、可计数的资源;配套 **NFD/GFD** 给节点打上"我有什么型号 GPU"的标签。

*EN:* The machine is launched, but as noted, k8s doesn't recognize the card. The **device-plugin** inside the GPU Operator runs on every GPU node, **discovers the cards and reports `nvidia.com/gpu` to k8s**, so k8s treats the GPU as a schedulable, countable resource; the accompanying **NFD/GFD** labels nodes with "what GPU model I have."

#### 决策 3.1:只装 device-plugin/NFD/GFD,关掉 driver/toolkit/dcgm/mig / Decision 3.1: Install only device-plugin/NFD/GFD, disable driver/toolkit/dcgm/mig
- **选择**:Operator 里 `driver`/`toolkit` disabled(AMI 已提供)、`dcgmExporter`/`mig` off。
  *EN:* **Choice**: in the Operator, `driver`/`toolkit` disabled (AMI already provides them), `dcgmExporter`/`mig` off.
- **思考**:Operator 是个"全家桶",但每个组件都是维护面和潜在故障点。只开真正需要的(device plugin 是让 GPU 可调度的最小必要件),其余用到再开。
  *EN:* **Reasoning**: the Operator is an "all-in-one bundle," but every component is a maintenance surface and potential failure point. Enable only what's truly needed (device plugin is the minimum necessary to make GPUs schedulable); turn on the rest when needed.
- **Trade-off**:
  - ✅ 最小攻击面/维护面;和决策 1.1(驱动交给 AMI)一致,不重复装 driver 冲突。
    *EN:* ✅ Minimal attack/maintenance surface; consistent with Decision 1.1 (driver from AMI), avoiding duplicate driver-install conflicts.
  - ❌ dcgm 监控此刻缺席——但这是**有意推迟**,后来在主题 4([#274](https://github.com/cognitiv/science-ops/pull/274))按需开启,且只在调优窗口开(PROF 计数有 1-2% 性能损耗)。
    *EN:* ❌ dcgm monitoring is absent at this point — but this is a **deliberate deferral**, later enabled on demand in Theme 4 ([#274](https://github.com/cognitiv/science-ops/pull/274)), and only during tuning windows (PROF counters cost 1-2% performance).
  - **判断**:先让"能跑"闭环,监控作为独立的、可开关的增量。
    *EN:* **Verdict**: close the "it runs" loop first; monitoring is an independent, toggleable increment.

#### 决策 3.2:用 Terraform 管 + `enable_gpu_operator` 开关,dev 开 prod 关 / Decision 3.2: Manage via Terraform + `enable_gpu_operator` toggle, dev on / prod off
- **选择**:Operator 作为 gated `helm_release` 放进 `k8s-addons` terraform 模块,dev `true` / prod `false`。
  *EN:* **Choice**: the Operator is a gated `helm_release` placed in the `k8s-addons` terraform module, dev `true` / prod `false`.
- **思考**:prod 当时还没有 GPU NodePool,装 Operator 没意义还占资源;用一个 per-env 开关让"同一份代码、不同环境不同行为"。
  *EN:* **Reasoning**: prod had no GPU NodePool yet, so installing the Operator is pointless and wastes resources; a per-env toggle enables "same code, different behavior per environment."
- **Trade-off**:
  - ✅ dev/prod 用同一套 IaC,靠开关而非分叉代码控制差异,降低漂移。
    *EN:* ✅ dev/prod share one IaC; differences are controlled by a toggle rather than forked code, reducing drift.
  - ❌ 引入条件逻辑(gated release),plan 输出要小心确认 prod 确实是 no-op(他在 PR 里专门核对了 prod plan byte-identical)。
    *EN:* ❌ Introduces conditional logic (gated release); the plan output must be carefully verified to ensure prod is truly a no-op (he specifically checked in the PR that the prod plan was byte-identical).

---

### 拼图 4:真实世界不掉链子 —— 容量兜底 + 复制到 prod / Piece 4: Stay reliable in the real world — capacity fallback + replicate to prod
**PR:** [science-ops#216](https://github.com/cognitiv/science-ops/pull/216)(子网)、[#273](https://github.com/cognitiv/science-ops/pull/273)/[#276](https://github.com/cognitiv/science-ops/pull/276)(fallback 机型)、[#238](https://github.com/cognitiv/science-ops/pull/238)(prod 复制)

理想配置在真实 AWS 上会遇到两类现实问题:

*EN:* The ideal config runs into two classes of real-world problems on actual AWS:

#### 决策 4.1:多机型 fallback 池 / Decision 4.1: Multi-family fallback pool
- **问题**:GPU 现货紧张,常触发 **ICE(Insufficient Capacity Error)**——想要的机型在某 AZ 没货。
  *EN:* **Problem**: GPU spot capacity is tight, frequently triggering **ICE (Insufficient Capacity Error)** — the desired family is out of stock in some AZ.
- **选择**:允许在 **g5(A10G)/ g6(L4)/ g6e(L40S)** 间降级([#276](https://github.com/cognitiv/science-ops/pull/276))。
  *EN:* **Choice**: allow degradation among **g5(A10G) / g6(L4) / g6e(L40S)** ([#276](https://github.com/cognitiv/science-ops/pull/276)).
- **Trade-off**:
  - ✅ 管道不因单机型缺货而停摆。
    *EN:* ✅ The pipeline doesn't stall because a single family is out of stock.
  - ❌ 降级到弱卡时吞吐下降,SLA 波动——需要下游/监控感知当前跑在哪款卡上。
    *EN:* ❌ Falling back to a weaker card lowers throughput and creates SLA fluctuation — downstream/monitoring must be aware of which card it's currently running on.
  - **判断**:embedding 刷新"慢一点"远好于"完全停",可用性优先。
    *EN:* **Verdict**: embedding refresh being "a bit slower" is far better than "fully stopped"; availability first.

#### 决策 4.2:补私有子网解决 IP 枯竭 / Decision 4.2: Add private subnets to solve IP exhaustion
- **问题**:有时 GPU 起不来不是没卡,而是某 AZ **私网 IP 耗尽**,Karpenter 无处落节点。
  *EN:* **Problem**: sometimes a GPU fails to launch not because there's no card, but because an AZ's **private IPs are exhausted**, leaving Karpenter nowhere to place the node.
- **选择**:补 c2/a2 私有子网([#216](https://github.com/cognitiv/science-ops/pull/216)),扩大可用 AZ。
  *EN:* **Choice**: add c2/a2 private subnets ([#216](https://github.com/cognitiv/science-ops/pull/216)) to expand usable AZs.
- **思考**:这是个容易被误判成"GPU 容量问题"的**网络问题**——体现了他能穿透表象定位真因(后面主题 3 的调试风格在这里已见端倪)。
  *EN:* **Reasoning**: this is a **network problem** easily misdiagnosed as a "GPU capacity problem" — showing he can see through surface symptoms to the true cause (the debugging style of Theme 3 is already visible here).

#### 决策 4.3:prod 复制走"基础设施先行、无 apply"的草稿式 / Decision 4.3: Replicate to prod via an "infra-first, no-apply" draft approach
- **选择**:[#238](https://github.com/cognitiv/science-ops/pull/238) 把 dev 验证过的整套(NodePool + Operator + 容忍 GPU taint 的 Datadog agent)搬到 prod,但**明确标注"未运行 terraform apply / kubectl apply,仅供 review"**。
  *EN:* **Choice**: [#238](https://github.com/cognitiv/science-ops/pull/238) moves the dev-validated whole set (NodePool + Operator + a Datadog agent that tolerates the GPU taint) to prod, but **explicitly marks it "no terraform apply / kubectl apply run, for review only."**
- **思考**:prod 是 auto-sync + selfHeal 的,改动一合就生效,风险高。用"infra-only 草稿 PR"把**评审**和**执行**解耦,先让人看懂全貌再受控执行。
  *EN:* **Reasoning**: prod is auto-sync + selfHeal, so changes take effect the moment they merge — high risk. Using an "infra-only draft PR" decouples **review** from **execution**: let people understand the full picture before controlled execution.
- **Trade-off**:
  - ✅ 降低 prod 变更风险,评审充分。
    *EN:* ✅ Lowers prod-change risk with thorough review.
  - ❌ 流程更慢(多一轮 review 才 apply)——但对 prod 首次上 GPU 是值得的。
    *EN:* ❌ Slower process (an extra review round before apply) — but worth it for prod's first GPU rollout.

---

## R — Result(结果 / Result)

- **交付了公司在 EKS 上的第一套 GPU 推理底座**:dev 与 prod 均可安全开出被 k8s 正确识别的 GPU 节点。
  *EN:* **Delivered the company's first GPU inference foundation on EKS**: both dev and prod can safely launch GPU nodes correctly recognized by k8s.
- **成本护栏成型**:三重门禁 + ResourceQuota(限 namespace、封顶 4 卡)确保这类贵资源不会被误用或失控。
  *EN:* **Cost guardrails in place**: triple gate + ResourceQuota (namespace-restricted, capped at 4 cards) ensure this expensive resource can't be misused or run out of control.
- **在真实容量约束下可用**:多机型 fallback + 多 AZ 子网,使管道不因 GPU 现货紧张而停摆。
  *EN:* **Usable under real capacity constraints**: multi-family fallback + multi-AZ subnets keep the pipeline from stalling due to tight GPU spot supply.
- **成为主题 2/3/4 的前提**:没有这块底座,`audience-embedding` 服务连"被调度到一张 GPU 上"都做不到——它是整条 embedding 生成管道能存在的物理地基。
  *EN:* **The prerequisite for Themes 2/3/4**: without this foundation, the `audience-embedding` service couldn't even "get scheduled onto a GPU" — it is the physical bedrock on which the whole embedding-generation pipeline exists.

---

## 决策哲学小结(面试可提炼的一句) / Decision philosophy (one line to distill in an interview)

> 这一主题贯穿一条主线:**因为 GPU 是公司第一次引入、且是单价最高的资源,所以每一个决策都在"能用"和"成本/安全可控"之间做取舍,并且一律偏向后者**——驱动交给 AMI(少维护)、三重门禁 + 配额(防误用、封成本)、Operator 最小安装(小维护面)、多机型兜底(牺牲性能一致换可用)、prod 草稿式上线(牺牲速度换安全)。这不是"把 GPU 跑起来"的堆砌,而是"**在一个没跑过 GPU 的成本敏感组织里,负责任地引入一类新资源**"的系统设计。
> *EN:* One thread runs through this theme: **because GPU is the company's first-ever and most expensive resource, every decision trades off between "it works" and "cost/safety under control," and consistently leans toward the latter** — driver from AMI (low maintenance), triple gate + quota (prevent misuse, cap cost), minimal Operator install (small maintenance surface), multi-family fallback (sacrifice performance consistency for availability), draft-style prod rollout (sacrifice speed for safety). This isn't a pile of "make GPU run," but the systems design of "**responsibly introducing a new resource class into a cost-sensitive org that has never run GPU**."

---

## 可能的追问 & 防守要点 / Likely follow-ups & defense points

| 追问 / Follow-up | 防守要点 / Defense point |
|---|---|
| "为什么不用 spot 省钱?" / "Why not use spot to save money?" | embedding 生成是持续管道,spot 被回收会打断且加剧 ICE;prod 选 on-demand 换稳定。可提"未来对可容忍中断的批处理再上 spot"。 / Embedding generation is a continuous pipeline; spot reclamation interrupts it and worsens ICE; prod chose on-demand for stability. Can mention "spot later for interruption-tolerant batch jobs." |
| "4 卡上限会不会太死?" / "Isn't a 4-card cap too rigid?" | 这是**有意的摩擦**——扩 GPU 应是有意识决定;改 ResourceQuota 一行即可提额,但强制走一次评审。 / It's **intentional friction** — scaling GPU should be a conscious decision; raising the quota is a one-line ResourceQuota change, but forces a review. |
| "为什么 device plugin 用 Operator 而不手装?" / "Why use the Operator for the device plugin instead of installing by hand?" | Operator 是官方维护、随 NFD/GFD 一体化;只开最小组件,避免全家桶的维护面。 / The Operator is officially maintained and integrates NFD/GFD; enable only minimal components to avoid the bundle's maintenance surface. |
| "多机型 fallback 导致吞吐不稳怎么办?" / "What about throughput instability from multi-family fallback?" | 靠主题 4 的 DCGM/benchmark 感知当前机型与利用率;可用性优先,性能波动可观测、可选型优化。 / Rely on Theme 4's DCGM/benchmarks to sense current family and utilization; availability first, performance fluctuation is observable and optimizable via instance selection. |
