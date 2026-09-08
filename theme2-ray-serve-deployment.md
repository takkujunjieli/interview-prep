# 主题 2:把 embedding 模型部署成生产级 Ray Serve GPU 服务 / Theme 2: Deploying the Embedding Model as a Production-Grade Ray Serve GPU Service

> 面试叙述文档 · STAR 结构 · 重点在「每个决策背后的思考与 trade-off」
> *EN:* Interview narrative doc · STAR structure · focused on "the reasoning and trade-offs behind each decision"
> 归属:tliu-cognitiv · 仓库:`science-ops`、`ML-ray` · 时间:2026-06 中 ~ 07 下
> *EN:* Owner: tliu-cognitiv · Repos: `science-ops`, `ML-ray` · Time: mid-2026-06 ~ late 07

---

## 一句话电梯陈述 / One-line elevator pitch

> 在主题 1 的 GPU 底座上,把研究团队的 URL-history encoder 从"一个 checkpoint"变成 **7×24、能弹性伸缩、零停机升级、拿不到卡也不崩** 的生产 Ray Serve 推理服务 `audience-embedding`——而且用**先 mock 跑通、再换真模型**的方式,把"部署基建能不能用"和"模型能不能用"两个难题解耦。
> *EN:* On Theme 1's GPU foundation, turned the research team's URL-history encoder from "a checkpoint" into `audience-embedding`, a **24/7, elastically autoscaling, zero-downtime-upgrade, doesn't-crash-when-cards-are-unavailable** production Ray Serve inference service — and used a **mock-first, then swap in the real model** approach to decouple the two hard problems of "does the deployment infra work" and "does the model work."

---

## S — Situation(背景 / Background)

- 主题 1 已经让集群**能安全开出 GPU 节点**,但集群里**没有模型服务框架**,更没有把 embedding 模型跑起来的东西。
  *EN:* Theme 1 already let the cluster **safely launch GPU nodes**, but the cluster had **no model-serving framework**, let alone anything to run the embedding model.
- 要上线的 `audience-embedding` 是 AudienceGPT / feature store 的燃料:输入用户 URL 浏览历史 → transformer encoder → 输出旅程 embedding(v1 是 `URLHistoryEncoder` whole_url checkpoint)。
  *EN:* The `audience-embedding` to be launched is the fuel for AudienceGPT / the feature store: input a user's URL browsing history → transformer encoder → output a journey embedding (v1 is the `URLHistoryEncoder` whole_url checkpoint).
- **两个难题纠缠在一起**:
  *EN:* **Two hard problems were entangled**:
  1. **服务基建**:Ray Serve → KubeRay → Karpenter 这条"replica → worker pod → GPU 节点"的自动伸缩链、Ingress、零停机升级,能不能跑通?
     *EN:* **Serving infra**: does the Ray Serve → KubeRay → Karpenter autoscaling chain ("replica → worker pod → GPU node"), Ingress, and zero-downtime upgrades actually work?
  2. **模型后端**:真实 PyTorch 模型 + Rust tokenizer + OpenAI 兼容 API 能不能端到端跑通?
     *EN:* **Model backend**: does the real PyTorch model + Rust tokenizer + OpenAI-compatible API work end to end?
- 如果两者一起上,出问题时**无法定位是基建还是模型的锅**。
  *EN:* If both go up together, when something breaks you **can't tell whether it's the infra's fault or the model's**.

---

## T — Task(目标 / Goal)

交付一个**可靠、可弹性伸缩、零停机、可在真实 GPU 容量约束下存活**的 `audience-embedding` Ray Serve 服务,dev 验证后推 prod。

*EN:* Deliver a **reliable, elastically autoscaling, zero-downtime, survivable-under-real-GPU-capacity-constraints** `audience-embedding` Ray Serve service, validated in dev then rolled to prod.

约束:每一步都要**可独立验证**,不能把基建和模型的风险混在一起。

*EN:* Constraint: every step must be **independently verifiable**; infra and model risks must not be mixed together.

---

## A — Action(做了什么 + 每个决策的思考与 trade-off / What was done + reasoning & trade-offs per decision)

### 决策 2.1:先 mock 跑通基建,再换真模型(核心方法论) / Decision 2.1: Get the infra working with a mock first, then swap in the real model (core methodology)
**PR:** [ML-ray#16](https://github.com/cognitiv/ML-ray/pull/16)(mock 镜像)、[science-ops#192](https://github.com/cognitiv/science-ops/pull/192)(mock RayService)、[ML-ray#19](https://github.com/cognitiv/ML-ray/pull/19) / [science-ops#194](https://github.com/cognitiv/science-ops/pull/194)(composition mock 压伸缩链)、[science-ops#199](https://github.com/cognitiv/science-ops/pull/199)(切真模型)

- **选择**:先用一个**确定性 mock embedding** 端点把整套 Serve 栈立起来,再升级成 **composition mock**(Driver → HeavyLoad/LightLoad,可控延迟),专门**压 Serve→KubeRay→Karpenter 的自动伸缩链**(replica → worker pod → 新节点),**最后**才把 `import_path` 从 mock 换成真的 audience-embedding([#199](https://github.com/cognitiv/science-ops/pull/199))。
  *EN:* **Choice**: first stand up the whole Serve stack with a **deterministic mock embedding** endpoint, then upgrade to a **composition mock** (Driver → HeavyLoad/LightLoad, controllable latency) to specifically **stress the Serve→KubeRay→Karpenter autoscaling chain** (replica → worker pod → new node), and **only at the end** swap `import_path` from mock to the real audience-embedding ([#199](https://github.com/cognitiv/science-ops/pull/199)).
- **思考**:mock 没有 GPU、没有权重、行为确定,能把"基建对不对"单独验证干净——autoscaling、Karpenter 供节点、零停机升级全都在 mock 上先跑通。
  *EN:* **Reasoning**: the mock has no GPU, no weights, and deterministic behavior, so it cleanly isolates "is the infra correct" — autoscaling, Karpenter node provisioning, and zero-downtime upgrades all get validated on the mock first.
- **Trade-off**:
  - ✅ **彻底解耦风险**:真模型上线时,基建已知是好的,出问题只可能是模型侧。
    *EN:* ✅ **Fully decouples risk**: when the real model goes live, the infra is known-good, so any issue can only be on the model side.
  - ✅ HeavyLoad/LightLoad 这种"可控负载"能精确触发扩缩容,比用真模型试伸缩快得多。
    *EN:* ✅ "Controllable load" like HeavyLoad/LightLoad triggers autoscaling precisely, far faster than testing scaling with the real model.
  - ❌ 前期要写一堆"用完就扔"的 mock 脚手架,看起来"没产出"。
    *EN:* ❌ Requires writing a lot of throwaway mock scaffolding up front, which looks like "no output."
  - **判断**:在一个全新的 Serve+GPU 栈上,**把不确定性逐个击破** 远比"一把梭"省时间——这是他整段工作里最能体现工程成熟度的方法论。
    *EN:* **Verdict**: on a brand-new Serve+GPU stack, **eliminating uncertainty one at a time** saves far more time than "all at once" — this is the methodology that best shows engineering maturity across his whole body of work.

### 决策 2.2:模型后端也分层落地(tokenizer 先行) / Decision 2.2: Land the model backend in layers too (tokenizer first)
**PR:** [ML-ray#21](https://github.com/cognitiv/ML-ray/pull/21)(OpenAI-shaped schema)、[ML-ray#23](https://github.com/cognitiv/ML-ray/pull/23)(Rust tokenizer)、[ML-ray#26](https://github.com/cognitiv/ML-ray/pull/26)(encoder backend)

- **选择**:先上 **OpenAI 兼容的 embedding schema**(标准契约),再上 **CPU-only 的 Rust `fast_embed` tokenizer**(`POST /tokenize`,无 torch/GPU/权重),让"真实 v1 tokenizer 端到端可达"**先于** GPU 模型后端存在;最后才 vendored 进真 encoder([#26](https://github.com/cognitiv/ML-ray/pull/26))。
  *EN:* **Choice**: first ship the **OpenAI-compatible embedding schema** (standard contract), then the **CPU-only Rust `fast_embed` tokenizer** (`POST /tokenize`, no torch/GPU/weights), making "the real v1 tokenizer reachable end to end" exist **before** the GPU model backend; only last, vendor in the real encoder ([#26](https://github.com/cognitiv/ML-ray/pull/26)).
- **思考**:tokenize(URL 历史切分/打包)是 CPU 侧、无 GPU 依赖的独立环节,先把它跑通,GPU 模型只需接在后面。OpenAI-shaped 契约让下游用标准客户端就能调。
  *EN:* **Reasoning**: tokenize (splitting/packing URL history) is a CPU-side, GPU-independent stage; get it working first, and the GPU model just plugs in behind it. The OpenAI-shaped contract lets downstream call it with a standard client.
- **Trade-off**:
  - ✅ 每层独立可测;tokenizer 用 Rust(libtorch-free PyO3 wheel)为后面 CPU 性能优化埋了伏笔(见主题 3 的 lazy tokenize)。
    *EN:* ✅ Each layer is independently testable; the tokenizer in Rust (a libtorch-free PyO3 wheel) sets up the later CPU performance optimization (see Theme 3's lazy tokenize).
  - ❌ 分层 = 更多 PR、更多中间态;但换来的是每一层都干净。
    *EN:* ❌ Layering = more PRs, more intermediate states; but in return each layer is clean.

### 决策 2.3:serving 栈与批处理 RayCluster 物理隔离 / Decision 2.3: Physically isolate the serving stack from the batch RayCluster
**PR:** [science-ops#192](https://github.com/cognitiv/science-ops/pull/192)

- **选择**:RayService 是**独立的一套**(自己的 head + autoscaler),和批处理用的 `ray-cluster-dev` **只共享 Karpenter node pool**,其余隔离。
  *EN:* **Choice**: the RayService is a **standalone set** (its own head + autoscaler), sharing **only the Karpenter node pool** with the batch `ray-cluster-dev`, isolated otherwise.
- **思考**:在线推理有 SLA,批处理作业负载抖动大,共用一个 Ray head 会互相影响。
  *EN:* **Reasoning**: online inference has an SLA, and batch jobs have volatile load; sharing one Ray head would let them interfere with each other.
- **Trade-off**:
  - ✅ 在线服务的可用性不被批处理拖累。
    *EN:* ✅ Online service availability isn't dragged down by batch jobs.
  - ❌ 多一套 head/autoscaler,资源略有重复。
    *EN:* ❌ An extra head/autoscaler, with slight resource duplication.
  - **判断**:在线 SLA > 少量资源节省。
    *EN:* **Verdict**: online SLA > small resource savings.

### 决策 2.4:把 Ray Serve 提升为独立的 app 级 Terraform 模块 / Decision 2.4: Promote Ray Serve to a standalone app-level Terraform module
**PR:** [science-ops#205](https://github.com/cognitiv/science-ops/pull/205)(加)、[#208](https://github.com/cognitiv/science-ops/pull/208)/[#210](https://github.com/cognitiv/science-ops/pull/210)(退役旧栈)、[#211](https://github.com/cognitiv/science-ops/pull/211)(re-land 到 main)

- **选择**:把 ray-serve 从 kuberay 平台层里拆出来,做成**和 europa-api 平级的独立模块**——自己的 `ray-serve` namespace、自己的 ACM 证书。走"先删旧、再加新"的 cutover。
  *EN:* **Choice**: split ray-serve out of the kuberay platform layer into a **standalone module peer to europa-api** — its own `ray-serve` namespace, its own ACM cert. Do a "delete old, then add new" cutover.
- **思考**:Ray Serve 是一个**服务框架**(承载多个 RayService),应该有框架级的独立所有权和边界,而不是塞在 kuberay 平台层里。
  *EN:* **Reasoning**: Ray Serve is a **serving framework** (hosting multiple RayServices) and should have framework-level standalone ownership and boundaries, not be crammed into the kuberay platform layer.
- **Trade-off**:
  - ✅ 清晰的框架级边界,未来加新 RayService 只需进这个模块。
    *EN:* ✅ Clear framework-level boundary; future RayServices just go into this module.
  - ❌ 迁移期有证书 churn([#210](https://github.com/cognitiv/science-ops/pull/210) 的 apply 销毁了旧 kuberay 证书,[#205](https://github.com/cognitiv/science-ops/pull/205) 用 `allow_overwrite` 重建验证 CNAME)、还踩了 stacked PR 误合进 base 分支的坑([#211](https://github.com/cognitiv/science-ops/pull/211) 重新 re-land)。
    *EN:* ❌ Migration-period cert churn ([#210](https://github.com/cognitiv/science-ops/pull/210)'s apply destroyed the old kuberay cert, [#205](https://github.com/cognitiv/science-ops/pull/205) rebuilt the validation CNAME with `allow_overwrite`), plus the pitfall of a stacked PR accidentally merged into a base branch ([#211](https://github.com/cognitiv/science-ops/pull/211) re-landed it).
  - **判断**:一次性的迁移阵痛换长期清晰的模块边界,值得。
    *EN:* **Verdict**: one-time migration pain for long-term clear module boundaries — worth it.

### 决策 2.5:一连串"在真实 GPU 上活下来"的可靠性修复 / Decision 2.5: A series of reliability fixes to "survive on real GPU"
- **机型钉在 Ada Lovelace(g6e/g6),排除 Turing(g4dn)**([#218](https://github.com/cognitiv/science-ops/pull/218)):把 nodeAffinity 拆成 `instance-family` 和 `instance-size` 两个独立可调的 matchExpression。排除 g4dn 是因为模型用 **bf16 + varlen kernel**,Turing 架构不支持。**Trade-off**:牺牲 g4dn 这个便宜选项换正确性;但把 family/size 拆成独立旋钮,以后加机型只改一个 list。
  *EN:* **Pin instance family to Ada Lovelace (g6e/g6), exclude Turing (g4dn)** ([#218](https://github.com/cognitiv/science-ops/pull/218)): split nodeAffinity into two independently tunable matchExpressions, `instance-family` and `instance-size`. g4dn is excluded because the model uses **bf16 + varlen kernel**, unsupported on the Turing architecture. **Trade-off**: sacrifice the cheap g4dn option for correctness; but splitting family/size into independent knobs means adding a family later is a one-list edit.
- **`minReplicas=1` 打赢 autoscaler-vs-GPU 冷启动竞态**([#221](https://github.com/cognitiv/science-ops/pull/221)):autoscaler 300s 超时比 GPU 节点冷启动还快,会误判"起不来"。钉住至少 1 个 replica。**Trade-off**:常驻 1 张卡有成本,但换来服务不会因冷启动竞态而空转。
  *EN:* **`minReplicas=1` wins the autoscaler-vs-GPU cold-start race** ([#221](https://github.com/cognitiv/science-ops/pull/221)): the autoscaler's 300s timeout is faster than a GPU node's cold start, so it wrongly judges "can't start." Pin at least 1 replica. **Trade-off**: keeping 1 card resident costs money, but the service won't idle due to a cold-start race.
- **serve pod 钉到 ALB 覆盖的 AZ(1b/1d)**([#230](https://github.com/cognitiv/science-ops/pull/230)/[#231](https://github.com/cognitiv/science-ops/pull/231)):外部 endpoint 503 的根因是 pod 落在了 ALB 没覆盖的 AZ。**Trade-off**:限制 AZ 会缩小 GPU 容量池(和主题 1 的多 AZ 兜底有张力),所以配了 g6e.2xlarge fallback 补偿。
  *EN:* **Pin serve pods to ALB-covered AZs (1b/1d)** ([#230](https://github.com/cognitiv/science-ops/pull/230)/[#231](https://github.com/cognitiv/science-ops/pull/231)): the root cause of external endpoint 503s was pods landing in an AZ the ALB didn't cover. **Trade-off**: restricting AZs shrinks the GPU capacity pool (in tension with Theme 1's multi-AZ fallback), so a g6e.2xlarge fallback was configured to compensate.
- **autoscaler 重试交给 Karpenter**([#275](https://github.com/cognitiv/science-ops/pull/275)):Ray v2 autoscaler 默认 300s×3 就永久放弃 Pending 的 GPU pod(prod 08-12 ICE 事故,25 分钟死区);把超时抬到 86400s、重试 10 万次,让 Pending pod 当"容量请求"、Karpenter 拥有重试循环。**Trade-off**:偏离 Ray 默认值(需核对 ray-2.53 源码确认 env 名),但把"等容量"这件事交给更懂容量的组件。
  *EN:* **Hand the autoscaler's retries to Karpenter** ([#275](https://github.com/cognitiv/science-ops/pull/275)): the Ray v2 autoscaler by default permanently gives up on a Pending GPU pod after 300s×3 (the prod 08-12 ICE incident, a 25-minute dead zone); raise the timeout to 86400s and retries to 100k, letting the Pending pod act as a "capacity request" while Karpenter owns the retry loop. **Trade-off**: deviates from Ray defaults (must check ray-2.53 source to confirm the env name), but delegates "waiting for capacity" to the component that understands capacity better.

### 决策 2.6:prod 分阶段上线 / Decision 2.6: Staged prod rollout
**PR:** [#238](https://github.com/cognitiv/science-ops/pull/238)(Stage 0:prod GPU 底座)、[#240](https://github.com/cognitiv/science-ops/pull/240)(terraform)、[#241](https://github.com/cognitiv/science-ops/pull/241)(manifests)

- **选择**:prod 严格分步——先给 prod GPU 容量(Stage 0),再 terraform,再 manifests,每步 dev 已验证。
  *EN:* **Choice**: strictly staged prod rollout — first give prod GPU capacity (Stage 0), then terraform, then manifests, each step already dev-validated.
- **Trade-off**:慢,但 prod 首次上 GPU 服务,分步可回滚 > 快。
  *EN:* **Trade-off**: slow, but for prod's first GPU service, staged and rollback-able > fast.

---

## R — Result(结果 / Result)

- **交付了生产级 `audience-embedding` Ray Serve 服务**:dev + prod,GPU 上运行,支持**自动伸缩**(Serve→KubeRay→Karpenter 全链)和**零停机升级**。
  *EN:* **Delivered a production-grade `audience-embedding` Ray Serve service**: dev + prod, running on GPU, supporting **autoscaling** (full Serve→KubeRay→Karpenter chain) and **zero-downtime upgrades**.
- **mock-first 方法论**让基建与模型风险彻底解耦,上线过程可控。
  *EN:* The **mock-first methodology** fully decoupled infra and model risk, keeping the rollout controllable.
- **一系列真实 GPU 可靠性问题被逐个修掉**:机型架构不匹配、autoscaler 冷启动竞态、AZ 导致的 503、ICE 容量放弃——服务在真实容量约束下能稳定存活。
  *EN:* **A series of real GPU reliability issues were fixed one by one**: instance-architecture mismatch, autoscaler cold-start race, AZ-caused 503s, ICE capacity give-up — the service survives stably under real capacity constraints.
- 为主题 3(在这个稳定服务上压榨吞吐)提供了平台。
  *EN:* Provided the platform for Theme 3 (squeezing throughput out of this stable service).

---

## 决策哲学小结 / Decision philosophy

> 主题 2 的主线是 **"逐个击破不确定性"**:先 mock 后真模型、tokenizer 先于 GPU 后端、serving 隔离于批处理、prod 分阶段。每一个"多写一层脚手架/多分一步"的决策,换来的都是**出问题时能立刻定位到是哪一层**。这是把"研究产物"工程化为"生产服务"的核心功夫。
> *EN:* The thread of Theme 2 is **"eliminate uncertainty one at a time"**: mock before real model, tokenizer before GPU backend, serving isolated from batch, staged prod. Every decision to "write one more scaffold layer / take one more step" buys **the ability to immediately locate which layer broke** when something fails. This is the core skill of engineering a "research artifact" into a "production service."

---

## 可能的追问 & 防守要点 / Likely follow-ups & defense points

| 追问 / Follow-up | 防守要点 / Defense point |
|---|---|
| "mock 那么多轮不浪费时间吗?" / "Aren't all those mock rounds a waste of time?" | 相反——mock 把 autoscaling/Karpenter/零停机升级单独验证干净,真模型上线零基建风险;composition mock 触发扩缩容比真模型快得多。 / On the contrary — the mock cleanly validates autoscaling/Karpenter/zero-downtime upgrades in isolation, so the real model launches with zero infra risk; the composition mock triggers scaling far faster than the real model. |
| "minReplicas=1 常驻一张卡不费钱?" / "Doesn't minReplicas=1 keeping a card resident cost money?" | 是成本,但换服务不因 autoscaler 300s 超时误杀冷启动 GPU 而空转;对有 SLA 的在线服务值得。 / It's a cost, but it prevents the service from idling when the autoscaler's 300s timeout wrongly kills a cold-starting GPU; worth it for an SLA-bound online service. |
| "AZ 钉死和主题 1 的多 AZ 兜底矛盾吗?" / "Does AZ pinning contradict Theme 1's multi-AZ fallback?" | 有张力,是权衡:必须落在 ALB 覆盖的 AZ 才对外可用,所以在允许的 AZ 内用 fallback 机型补容量。 / There's tension — it's a trade-off: pods must land in ALB-covered AZs to be externally reachable, so within the allowed AZs a fallback family compensates for capacity. |
| "为什么排除 g4dn?" / "Why exclude g4dn?" | 模型用 bf16 + varlen flash attention kernel,Turing(g4dn)不支持;正确性优先于便宜。 / The model uses bf16 + varlen flash attention kernel, unsupported on Turing (g4dn); correctness over cheapness. |
