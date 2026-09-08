# 主题 1:在 EKS 上从零引入 GPU 推理基础设施

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> 归属:tliu-cognitiv · 仓库:`science-ops`、`ML-ray` · 时间:2026-06 起

---

## 一句话电梯陈述

> 把一个纯 CPU、由 Karpenter 自动扩容的 EKS 集群,改造成能**安全、成本受控地**运行 GPU 推理的平台——这是公司在 Kubernetes 上的**第一块 GPU 足迹**,为后续的 `audience-embedding`(用户旅程 embedding 生成)服务提供物理地基。

---

## S — Situation(背景)

### 业务背景
Cognitiv 是一个 DSP(深度学习广告平台,DLAP)。平台的核心护城河是:用 LLM 派生的 **embedding** 理解每个页面和用户(维护 50 亿+ URL embedding、每天为数亿用户刷新旅程 embedding),把这些向量**缓存进 feature store**,让实时出价和 AudienceGPT 微秒级查表使用——**绝不在竞价热路径里真的调用 LLM/大模型**。

### 技术现状(痛点)
- 整个 ML infra 历史上是 **CPU** 的:特征生成走 Spark / Ray on CPU。
- 一旦要把 **transformer embedding 产品化**,CPU 推理吞吐不够、成本不划算——必须引入 **GPU 推理**。
- 但集群此前**从未跑过 GPU**:没有 GPU 节点池、没有 device plugin、没有 GPU 监控、没有成本护栏。
- GPU 是集群里**单价最高的资源**(L40S/g6e 按需每小时数美元),在一个成本敏感的 adtech 公司里,"随便开卡"是不可接受的。

### 核心矛盾
> 既要**快速让 embedding 服务能跑在 GPU 上**,又要保证这类全新的贵资源**不被误用、开销有硬上限、且在 AWS GPU 供应紧张的现实下不掉链子**。

---

## T — Task(目标)

补齐"让一个纯 CPU 集群能安全运行 GPU 工作负载"所缺的**四块拼图**:

1. **能开出 GPU 机器** —— Karpenter 层的 provisioning 能力。
2. **只让授权负载安全地用、且成本有硬上限** —— 多重调度门禁。
3. **让 k8s "看见" GPU** —— device plugin / GPU Operator。
4. **在真实世界(容量紧张)不掉链子,并复制到 prod** —— 容量兜底 + 环境对齐。

约束:
- **dev 先行、prod 后跟**:所有东西先在 dev 验证,prod 只接受被验证过的配置。
- **成本可控优先于功能齐全**:每个决策都要能回答"这会不会让 GPU 花超"。

---

## A — Action(做了什么 + 每个决策的思考与 trade-off)

### 拼图 1:能开出 GPU 机器 —— NodePool + EC2NodeClass
**PR:** [science-ops#180](https://github.com/cognitiv/science-ops/pull/180)(EC2NodeClass)、[science-ops#179](https://github.com/cognitiv/science-ops/pull/179)(GPU NodePool)

Karpenter 用两个对象描述"我能开什么机器":
- **EC2NodeClass**(AWS 层):用哪个 AMI、哪些子网、什么 IAM 角色。
- **GPU NodePool**(调度层):允许哪些机型、on-demand/spot、上限几张卡。

#### 决策 1.1:驱动交给 AMI,而不是自己装
- **选择**:用 **AL2023 加速版 AMI**(预装 NVIDIA 驱动),而不是用基础 AMI + GPU Operator 自己装 driver/toolkit。
- **思考**:driver 版本和内核、CUDA 强耦合,自己维护一层意味着每次升级都要验证兼容性。
- **Trade-off**:
  - ✅ 少维护一层,节点启动更快(不用等 driver 编译/安装)。
  - ❌ 驱动版本被 AMI 锁定,要用更新的 CUDA 特性时不够灵活。
  - **判断**:embedding 推理不需要最前沿 CUDA 特性,稳定和低维护更重要 → 选 AMI 内置。

#### 决策 1.2:允许多机型而非钉死一款
- **选择**:NodePool 允许 `g4dn`(T4)/ `g6`(L4)/ `g6e`(L40S)一组机型,而不是只允许 L40S。
- **思考**:后面(拼图 4)会展开——GPU 现货供应紧张,钉死单一机型会因拿不到卡而 Pending。
- **Trade-off**:
  - ✅ 容量弹性:一款拿不到可以降级到另一款。
  - ❌ 性能不一致:T4/L4/L40S 算力差很多,调度到哪款会影响吞吐,需要下游服务能容忍。
  - **判断**:可用性 > 单机型性能一致性;性能问题留给主题 3/4 的 benchmark 去量化选型。

---

### 拼图 2:防止误用 —— 三重调度门禁 + ResourceQuota
**PR:** [science-ops#179](https://github.com/cognitiv/science-ops/pull/179)

GPU 一小时数美元,绝不能让普通 CPU pod 稀里糊涂调上去烧钱。设了**三把钥匙 + 一道配额**,一个 pod 必须**全部满足**才能用 GPU:

1. **Taint(节点拒止牌)**:GPU 节点自带 `nvidia.com/gpu=true:NoSchedule`,默认**拒绝所有 pod**。
2. **Toleration + nodeSelector**:pod 必须声明容忍该 taint + `nodeSelector: {workload-type: gpu}`(主动举手要 GPU 节点)。
3. **`nvidia.com/gpu` resource request**:pod 声明要几张卡,device plugin 才真的分配。
4. **ResourceQuota**:限制**只有 `argo-workflows` namespace** 能消费 GPU,**全局上限 4 张卡**。

#### 决策 2.1:为什么要"三重"而不是一重
- **思考**:单靠 `nvidia.com/gpu` request 也能保证只有要卡的 pod 占卡,但**防不住"误配置"**——比如有人给一个不该上 GPU 的 pod 加了 GPU request。taint 是"默认拒绝"的兜底,nodeSelector 是"显式意图"的声明,三者叠加形成**纵深防御**。
- **Trade-off**:
  - ✅ 极难误用:要三把钥匙全配对才行,几乎排除"手滑烧钱"。
  - ❌ 使用门槛变高:每个想用 GPU 的团队都得正确写全三样,文档/沟通成本增加(所以他配了 `gpu-instance-options.md` + README)。
  - **判断**:在"公司第一次上 GPU、没人有经验"的阶段,**防呆 > 便利**。

#### 决策 2.2:ResourceQuota 限 namespace + 限总量
- **选择**:不只限"哪个 namespace 能用",还限"全局最多 4 张卡"。
- **思考**:门禁只解决"谁能用",不解决"用多少"。没有总量上限的话,一个跑飞的 autoscaling 实验能把卡开到天上。ResourceQuota 是**成本的硬天花板**——就算逻辑出 bug,账单也封顶。
- **Trade-off**:
  - ✅ 成本炸弹半径可控:最坏情况可预测(4 卡)。
  - ❌ 扩容需要改配置:真要跑更大规模时,得显式提额度(但这正是"想要的摩擦"——扩 GPU 应该是一个**有意识的决定**,而不是自动发生)。

---

### 拼图 3:让 k8s "看见" GPU —— NVIDIA GPU Operator
**PR:** [science-ops#182](https://github.com/cognitiv/science-ops/pull/182)

机器开出来了,但 k8s 默认不认识卡。GPU Operator 里的 **device-plugin** 在每个 GPU 节点上跑,**发现卡并向 k8s 上报 `nvidia.com/gpu`**,k8s 才把 GPU 当成可调度、可计数的资源;配套 **NFD/GFD** 给节点打上 GPU 型号标签。

#### 决策 3.1:只装 device-plugin/NFD/GFD,关掉 driver/toolkit/dcgm/mig
- **选择**:Operator 里 `driver`/`toolkit` disabled(AMI 已提供)、`dcgmExporter`/`mig` off。
- **思考**:Operator 是个"全家桶",但每个组件都是维护面和潜在故障点。只开真正需要的(device plugin 是让 GPU 可调度的最小必要件),其余用到再开。
- **Trade-off**:
  - ✅ 最小攻击面/维护面;和决策 1.1(驱动交给 AMI)一致,不重复装 driver 冲突。
  - ❌ dcgm 监控此刻缺席——但这是**有意推迟**,后来在主题 4([#274](https://github.com/cognitiv/science-ops/pull/274))按需开启,且只在调优窗口开(PROF 计数有 1-2% 性能损耗)。
  - **判断**:先让"能跑"闭环,监控作为独立的、可开关的增量。

#### 决策 3.2:用 Terraform 管 + `enable_gpu_operator` 开关,dev 开 prod 关
- **选择**:Operator 作为 gated `helm_release` 放进 `k8s-addons` terraform 模块,dev `true` / prod `false`。
- **思考**:prod 当时还没有 GPU NodePool,装 Operator 没意义还占资源;用一个 per-env 开关让"同一份代码、不同环境不同行为"。
- **Trade-off**:
  - ✅ dev/prod 用同一套 IaC,靠开关而非分叉代码控制差异,降低漂移。
  - ❌ 引入条件逻辑(gated release),plan 输出要小心确认 prod 确实是 no-op(他在 PR 里专门核对了 prod plan byte-identical)。

---

### 拼图 4:真实世界不掉链子 —— 容量兜底 + 复制到 prod
**PR:** [science-ops#216](https://github.com/cognitiv/science-ops/pull/216)(子网)、[#273](https://github.com/cognitiv/science-ops/pull/273)/[#276](https://github.com/cognitiv/science-ops/pull/276)(fallback 机型)、[#238](https://github.com/cognitiv/science-ops/pull/238)(prod 复制)

理想配置在真实 AWS 上会遇到两类现实问题:

#### 决策 4.1:多机型 fallback 池
- **问题**:GPU 现货紧张,常触发 **ICE(Insufficient Capacity Error)**——想要的机型在某 AZ 没货。
- **选择**:允许在 **g5(A10G)/ g6(L4)/ g6e(L40S)** 间降级([#276](https://github.com/cognitiv/science-ops/pull/276))。
- **Trade-off**:
  - ✅ 管道不因单机型缺货而停摆。
  - ❌ 降级到弱卡时吞吐下降,SLA 波动——需要下游/监控感知当前跑在哪款卡上。
  - **判断**:embedding 刷新"慢一点"远好于"完全停",可用性优先。

#### 决策 4.2:补私有子网解决 IP 枯竭
- **问题**:有时 GPU 起不来不是没卡,而是某 AZ **私网 IP 耗尽**,Karpenter 无处落节点。
- **选择**:补 c2/a2 私有子网([#216](https://github.com/cognitiv/science-ops/pull/216)),扩大可用 AZ。
- **思考**:这是个容易被误判成"GPU 容量问题"的**网络问题**——体现了他能穿透表象定位真因(后面主题 3 的调试风格在这里已见端倪)。

#### 决策 4.3:prod 复制走"基础设施先行、无 apply"的草稿式
- **选择**:[#238](https://github.com/cognitiv/science-ops/pull/238) 把 dev 验证过的整套(NodePool + Operator + 容忍 GPU taint 的 Datadog agent)搬到 prod,但**明确标注"未运行 terraform apply / kubectl apply,仅供 review"**。
- **思考**:prod 是 auto-sync + selfHeal 的,改动一合就生效,风险高。用"infra-only 草稿 PR"把**评审**和**执行**解耦,先让人看懂全貌再受控执行。
- **Trade-off**:
  - ✅ 降低 prod 变更风险,评审充分。
  - ❌ 流程更慢(多一轮 review 才 apply)——但对 prod 首次上 GPU 是值得的。

---

## R — Result(结果)

- **交付了公司在 EKS 上的第一套 GPU 推理底座**:dev 与 prod 均可安全开出被 k8s 正确识别的 GPU 节点。
- **成本护栏成型**:三重门禁 + ResourceQuota(限 namespace、封顶 4 卡)确保这类贵资源不会被误用或失控。
- **在真实容量约束下可用**:多机型 fallback + 多 AZ 子网,使管道不因 GPU 现货紧张而停摆。
- **成为主题 2/3/4 的前提**:没有这块底座,`audience-embedding` 服务连"被调度到一张 GPU 上"都做不到——它是整条 embedding 生成管道能存在的物理地基。

---

## 决策哲学小结(面试可提炼的一句)

> 这一主题贯穿一条主线:**因为 GPU 是公司第一次引入、且是单价最高的资源,所以每一个决策都在"能用"和"成本/安全可控"之间做取舍,并且一律偏向后者**——驱动交给 AMI(少维护)、三重门禁 + 配额(防误用、封成本)、Operator 最小安装(小维护面)、多机型兜底(牺牲性能一致换可用)、prod 草稿式上线(牺牲速度换安全)。这不是"把 GPU 跑起来"的堆砌,而是"**在一个没跑过 GPU 的成本敏感组织里,负责任地引入一类新资源**"的系统设计。

---

## 可能的追问 & 防守要点

| 追问 | 防守要点 |
|---|---|
| "为什么不用 spot 省钱?" | embedding 生成是持续管道,spot 被回收会打断且加剧 ICE;prod 选 on-demand 换稳定。可提"未来对可容忍中断的批处理再上 spot"。 |
| "4 卡上限会不会太死?" | 这是**有意的摩擦**——扩 GPU 应是有意识决定;改 ResourceQuota 一行即可提额,但强制走一次评审。 |
| "为什么 device plugin 用 Operator 而不手装?" | Operator 是官方维护、随 NFD/GFD 一体化;只开最小组件,避免全家桶的维护面。 |
| "多机型 fallback 导致吞吐不稳怎么办?" | 靠主题 4 的 DCGM/benchmark 感知当前机型与利用率;可用性优先,性能波动可观测、可选型优化。 |
