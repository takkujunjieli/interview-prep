# Interview Cheat Sheet — Cognitiv (ML Infra / Platform)

Two résumé bullets, two stories, written to be **spoken out loud**. Read the
walkthrough at talking speed; the em-dashes and line breaks are breath points.
Drop to the probe answers only if pushed. Guardrails keep you honest under fire.

---

## §0 — 60-second opener & system vocabulary

Lead here if the HM opens with "tell me about what you worked on" or "what does
Cognitiv do." It frames the business, then lands you on the map. Then pivot into a
story.

**The 30-second business frame (say it out loud):**

> Cognitiv is a DSP — the buy side of programmatic. We brand it as a Deep Learning
> Advertising Platform: a bid request comes in, and in milliseconds a deep model
> scores whether that impression is worth buying for one of our advertisers, at what
> price. The edge is that we run custom deep-learning and LLM-derived features
> impression-by-impression, under the SSP's latency and cost budget. I worked on the
> feature and model-delivery side of that — the pipelines that produce the signals
> those models consume, and the platform that ships them.

**Four product lines — the 2×2 that makes them click:**

|                        | **Cognitiv bids (RTB)**        | **Client's DSP bids (RTL / Deal ID)** |
| ---------------------- | ------------------------------ | ------------------------------------- |
| **Custom model / KPI** | **Core** (flagship)            | **Curation** (same brain, curates supply) |
| **Content**            | —                              | **ContextGPT** (page semantics)       |
| **User intent**        | AudienceGPT can run via RTB    | **AudienceGPT** (intent audiences)    |

> One line to remember it: *Core vs Curation = whose DSP does the bidding;
> ContextGPT vs AudienceGPT = are you targeting the content or the person. All four
> share one feature store and model base — and that base is what I fed.*

**System codenames (say the internal name, not the generic term):**

| Codename | What it is | Generic term | Touched by my PRs |
| --- | --- | --- | --- |
| **Leo** | Feature store & serving (online + offline) | "the feature store / registry" | ✅ register features, push cog_iid to feature sets 26 / 67 |
| **Antares** | Model prediction inference | "model serving" | ✅ in-house Antares HTTP client |
| **Aries** | Offline feature store + projection + logging pipeline | "offline store / projection" | ✅ Iceberg feature tables land here |
| **IDG3 / Ursa** | Identity graph; `cog_iid` = Cognitiv IID | "identity / user id" | ✅ cog_iid aggregation level |
| **Europa** | Strategy automation (Data Science) | "auto-triggered runs" | ✅ `europa_model_reference_id` gate |
| **Draco** | Real-time bidding engine | "the bidder" | ✗ downstream consumer |
| **Corvus** | Centralized real-time logging | "win/bid logging" | ✗ (relevant to feature-logging tradeoff) |

**The one tie-in that expands your scope (drop it whenever you can):**

> The features I build aren't scoped to one product. My URL/site-embedding features
> feed **ContextGPT's** page comprehension; my **cog_iid** aggregation feeds
> **AudienceGPT's** intent modeling; and the same **Leo** feature store also serves
> **Core** bidding and **Curation** supply-scoring. One feature base, four products.

**Data providers (useful when talking online/offline parity):** `1` = AWS us-east-1
online → Core RTB · `2` = ClickHouse offline → **Projection** (training) · `4` =
Equinix DC10 online → ContextGPT / AudienceGPT (RTL). A feature activated to both
`1` and `2` is the same definition serving online inference and offline training —
that's the parity mechanism.

---

## Story 1 — Feature-as-Code pipelines that stay consistent from training to bidding

**Spoken walkthrough (~90 sec) — context first, then a concrete example:**

> "I built several feature-generation pipelines. The shape is consistent: a **Ray**
> job downloads and cleans a raw vendor source and lands it as CSV or Parquet on S3;
> a **Spark** job does the heavy transform and writes the feature table to Iceberg;
> and the feature itself is registered in **Leo**, our feature store, so it's
> available for both offline training and online serving. Building these, I kept
> hitting two problems, and closing them is the part I'm proud of.
>
> The first was **skew** — a feature value coming out wrong because of a tricky type
> transformation, or a column that didn't line up with what the definition expected.
> Fundamentally that's a gap between the **producer layer** — the Spark job that
> generates the values — and the **definition layer**. I closed it two ways. First,
> I moved the definition into code: features are defined as code in a registry, one
> single source of truth, instead of a schema loosely living in a database. Second,
> I added a **schema-parity check** that diff-verifies the pipeline's output —
> column names, order, types — against the registry definition before the feature
> set is locked. So a value can't silently land in the wrong feature slot; the build
> fails first.
>
> The second problem was **reproducibility**. Researchers constantly need to re-run a
> feature set exactly as it was, or test a slight variation — and that was hard,
> because there was no clean way to pin down which build produced which feature set.
> So I **versioned** each feature set with a git release tag and recorded the build
> metadata — the exact jar and commit. Now any feature set can be traced back to its
> build, reused, or backfilled to that same version. That turns a feature set from a
> one-off artifact into something reproducible and safe to experiment on — which
> matters because those same features feed Core bidding, Curation, and the GPT
> products, so a silent change is expensive."



**If they probe (say it out loud like this):**

- *"Where does 100M requests a day come from?"* →
  > That's the request-level scale of the Core DSP — wins alone are about 50M a day. My pipelines feed the models that score that traffic; I don't own the bidding engine itself, Draco.

- *"Where do the Spark jobs actually run — is that on your Kubernetes cluster?"* →
  > Yes — production Spark runs on **EMR on EKS**, on the same `ml-eks-prod` cluster that hosts our services and ArgoCD. EMR registers a virtual cluster that maps to a namespace, and each job's driver and executors run as pods there. We picked EMR on EKS over Serverless deliberately: shuffle-heavy feature jobs need local **NVMe** for shuffle storage, so we pin executors to NVMe instance types with an S3-hosted pod template — that pod-level control is exactly what Serverless doesn't give you. We also get to share node capacity with other workloads and reuse our IRSA, monitoring, and GitOps tooling, while still getting EMR's managed Spark runtime.
  >
  > *(If they push on EMR Serverless vs EMR on EKS:)* The difference is who owns the compute cluster. **EMR Serverless** — AWS owns it, invisible, zero cluster ops, no pod-level control, pay per job; good for ad-hoc work. **EMR on EKS** — you bring your own EKS cluster and Spark runs as pods on it, so you control instance types and share capacity with other K8s workloads, at the cost of owning the cluster ops. Our prod feature jobs are shuffle- and NVMe-sensitive, so EMR on EKS is the right call; Serverless is just our dev stopgap.

- *"What is Ray, in one line?"* →
  > Ray is a distributed-execution framework for Python — you mark a Python function `remote` and it fans the work out across a cluster. In our stack it's the **producer** stage: the download-and-clean jobs that pull a raw vendor source and land it as CSV/Parquet on S3. Minimal shape: `@ray.remote def fetch(shard): ...` then `ray.get([fetch.remote(s) for s in shards])`. We use Ray there because that stage is Python- and IO-heavy — fetching a feed, running a binary transformer — which fits Ray better than Spark's SQL/dataframe model. It runs on our EKS via KubeRay.

- *"What is Spark, in one line?"* →
  > Spark is a distributed data-processing engine for large-scale joins and aggregations that don't fit on a single machine. In our stack it's the **feature-computation** stage — read the raw or 1-day tables, do the heavy transform, and write the feature table to Iceberg. Minimal shape: `spark.read.table(in).groupBy("cog_iid").agg(avg(...)).writeTo(out)` — e.g. rolling a per-day cog_iid table into a 3-day aggregate. It runs on EMR on EKS.

- *"Is there a standard way to do that schema-parity check?"* →
  > Yes — think of it as two levels. The strongest is **contract-first codegen**: define the schema once in a single source and generate both sides from it, so the producer's write schema and the definition's read schema can't drift by construction. We already have that primitive internally — platform-schemas, our FlatBuffers `.fbs` definitions — so that's the ideal end state. The pragmatic guard, is a **CI-time schema diff**: extract the pipeline's real output schema — column names, order, types — and assert it field-for-field against the registry definition before the feature set is locked, failing the build on any divergence. It's the same idea as golden-snapshot testing: an accidental schema change can't slip through silently.


**Guardrails (don't overclaim):**
- Features **feed** models serving 100M+ requests — don't say you built the serving/bidding system.
- Parity = **a mechanism plus an ~86% ongoing target**, never "I eliminated skew, 100%."

---

## Story 2 — GitOps consolidation that killed manual Kubernetes drift

**Spoken walkthrough (~75 sec):**

> The starting point was that our Kubernetes deployments were hand-applied. Someone with cluster access would kubectl-apply a change by hand — and different people did it different ways: some used Terraform, which is push-style — it sets the expected state but doesn't know the actual running state — and others just clicked through the UI. So you got configuration drift, and a single deploy could take days once you factor in coordination and cleanup.
>
> What I did was consolidate all of that onto GitOps with ArgoCD. The core pattern is App-of-Apps — a root application syncs a whole tree of child Applications. So onboarding a new service becomes dropping in one YAML file instead of a manual apply.
>
> It's a hybrid repo setup. The ArgoCD Application and AppProject definitions live in a dedicated GitOps repo, but the actual workload manifests stay in their home repo. 
>
> Then there's a policy-as-code layer on top. Each AppProject whitelists which repos and namespaces an app is even allowed to touch. CODEOWNERS plus branch protection gate every change. And for operators that bundle their own CRDs, I pinned them to a no-prune protection pattern — because if ArgoCD ever pruned a bundled CRD, it would cascade-delete every custom resource of that kind across the whole cluster. Secrets also moved off hand-maintained files onto External Secrets Operator with IRSA.
>
> Net effect: you merge a PR, and auto-sync with self-heal reconciles the cluster in about thirty seconds. Deployment went from days to minutes, and dev-prod config is consistent by construction — because it's all declarative and diffable, drift can't silently creep in.

**The war story to tell (say it if they ask "what was the hardest part"):**

> Prod had one service stuck permanently OutOfSync. The root cause was subtle: the External Secrets webhook injects default fields the chart doesn't declare, and ArgoCD's legacy three-way-merge diff flagged those as drift, while the server-side apply was a no-op on them — so it looped forever. I reproduced it deliberately on dev first, confirmed the ServerSideDiff fix there, then rolled it to prod. Reproduce, verify, ship — I didn't want to guess-and-check on production.

**If they probe (say it out loud like this):**

- *"'Days to minutes' — where were the days?"* →
  > That's end-to-end delivery, not raw apply time. Before GitOps a change meant coordination plus a manual apply by someone with access, often with drift to reconcile after. After, it's merge and ArgoCD auto-syncs in about thirty seconds.

- *"'100% dev-prod consistency' — how did you measure it?"* →
  > It's structural, not a measured percentage. The config is fully declarative and diffable, and dev and prod only differ in explicit values files — so silent drift can't happen by construction.

- *"Why App-of-Apps instead of just a pile of individual Applications?"* →
  > Because it closes the GitOps loop one level up. Without it, each Application is a CR you kubectl-apply by hand — which is the exact manual-drift problem I was killing, just moved up a layer: nobody reconciles the Application objects themselves, so they can be edited or deleted out from under you. With App-of-Apps, one root Application watches a directory of child Application manifests and syncs them — so the *set of apps* is itself declarative and self-healed. I also split it into a root-infra and a root-app, so operators and CRDs come up before the workloads that depend on them.

- *"Why a hybrid repo split — why not put everything in one place?"* →
  > I thought about it as three models. Fully **decentralized** — every service keeps its code, Helm charts, and env config in its own repo — gives developers maximum autonomy, but the infra team can't enforce global security or audit the whole cluster from one place. Fully **centralized** — all Kubernetes manifests pulled into one infra repo — gives excellent control and a single source of truth, but it's a bottleneck: developers wait on the infra team for even small changes, which slows deployment. I went **hybrid**. The *control plane* is centralized: the ArgoCD Application and AppProject definitions, the sync policy, and the policy-as-code guardrails all live in the dedicated GitOps repo — so infra owns what's allowed to deploy where and with what permissions, and can audit the whole fleet from one tree. But the actual *workload manifests* stay decentralized in each service's home repo, so developers keep iterating without waiting on us. Net: devs own their manifests, infra owns the delivery policy — autonomy balanced against central control and audit.

- *"Why not just let ArgoCD prune everything?"* →
  > Because some operators ship their CRDs in the same chart as the controller. If a prune ever caught one of those CRDs, it'd cascade-delete every custom resource of that kind cluster-wide. So on those, prune stays off — a permanent, deliberate exception.

- *"ArgoCD and Argo Workflows — same thing?"* (easy to conflate; getting it wrong looks bad) →
  > No, two different tools that just share the "Argo" name. **ArgoCD** is GitOps continuous delivery — it manages *desired state*, the long-lived declarative resources that should always exist, and continuously reconciles the cluster to Git. **Argo Workflows** is a job/DAG engine — it runs *run-once tasks* on a schedule. So a Spark feature job isn't in ArgoCD: a job starts, computes, and exits, which is the opposite lifecycle — if ArgoCD managed it, self-heal would try to re-run a finished job. Argo Workflows fires it via a CronWorkflow, and the job actually runs through EMR's StartJobRun on EKS, so its pods are created by EMR, never declared in Git. The nuance: the CronWorkflow/WorkflowTemplate *definitions* can live in GitOps under ArgoCD; each individual *run* does not.

**PRs to name if asked for specifics:** ML-gitops #4/#17 (App-of-Apps) · #8/#18/#19 (migrate kubectl-applied apps in) · #16/#17 (AppProject policy) · #22 (no-prune on CRD-bundling operator) · #24→#25→#26 (the SSA-diff root-cause chain) · science-ops #139 (CODEOWNERS) / #148 (Server-Side Diff) / #87/#131 (ESO IRSA).

**Guardrails (don't overclaim):**
- "Days to minutes" and "100% consistency" are **structural / end-to-end framings** — lead with the before/after story, not the raw numbers.
- Say "I consolidated the ML side onto GitOps," not "I owned all of company infra."

---

### Telling order
Lead with **Story 2** — it's the most fully backed by the PRs and has the crisp
SSA-diff root-cause. Then **Story 1** for end-to-end feature pipelines. Platform/SRE
panel → push Story 2; ML/data panel → push Story 1. Whatever the bullet, always be
ready to **drop from the metric to one concrete PR** — that's what makes it credible.

---

## Appendix — Kubernetes fundamentals (this team weighs K8s heavily)

Not tied to either story — the base K8s knowledge to have ready. Say it in your own
words; each entry is one clean answer.

**1. What is Kubernetes, in one line?**
> A declarative container-orchestration platform: you declare a desired state, and a set of controllers run a continuous reconciliation loop that drives the cluster toward it. Everything else — scheduling pods onto nodes, self-healing (restart/reschedule failed pods), service discovery and load balancing (Services + DNS), horizontal scaling, rolling updates and rollback, config/secret injection, storage orchestration — falls out of that one idea. And it's extensible: CRDs plus operators let you manage your own resource types with the same reconciliation model. GitOps just pushes that desired state out to Git.

**2. Terraform vs ArgoCD vs K8s vs EKS — how they relate**
> **K8s** is the abstraction — the API and the reconcile model. **EKS** is AWS's managed implementation of it, so "deploy to EKS" just means "deploy to a K8s cluster AWS runs the control plane for." **Terraform** provisions the infrastructure: the EKS cluster itself, VPC, node groups, IAM/IRSA roles — Day-0, run on `apply`. **ArgoCD** runs *inside* the cluster and continuously delivers the *applications* into it from Git — Day 1-2. The dividing line is "cloud/infra vs in-cluster apps," and the classic handoff is IRSA: Terraform creates the IAM role and outputs its ARN, then an ArgoCD-managed Helm value references that ARN as a service-account annotation. Terraform makes the identity, ArgoCD consumes it. Grey zone like Karpenter gets split — controller in Terraform (needs IAM/SQS), NodePools in ArgoCD.

**3. Sync semantics — prune / selfHeal / allowEmpty (as a set)**
> These three make ArgoCD's reconciliation two-directional and safe. **prune**: on sync, delete cluster resources that are no longer in Git — that's what keeps Git the single source of truth with no orphans. **selfHeal**: the other direction — if someone hand-edits the cluster, pull it back to what Git says. **allowEmpty: false**: a guardrail so that if a Git path goes empty (usually a mistake, not intent), prune doesn't wipe the whole tree. And on CRD-bundling operators I keep prune off entirely, because pruning a bundled CRD cascade-deletes every custom resource of that kind cluster-wide.

**4. Concrete K8s hands-on (beyond ArgoCD) — two examples**
> *Node autoscaling / Karpenter*: NodePools define what capacity Karpenter can spin up. We split ownership — the Karpenter controller and its EC2NodeClass live in Terraform because they need IAM/SQS/subnet wiring, but the NodePool definitions are GitOps-managed in ArgoCD so capacity policy is versioned and reviewable.
> *Storage / PVC*: one feature job's download-and-transform scratch was overflowing the node root disk and going unschedulable at a 120Gi ephemeral request. I moved the scratch onto a per-run EBS PVC via `volumeClaimTemplates`, mounted at `/tmp`, with `volumeClaimGC: OnWorkflowCompletion` so no EBS leaks — dropping the node ephemeral-storage request from 120Gi to 8Gi. That's Kubernetes storage orchestration and pod scheduling, hands-on.

**Quick concept checklist (have a one-liner for each):** declarative + reconciliation ·
self-heal · prune / allowEmpty · Pod vs Deployment vs Service · CRD + operator ·
IRSA · ServerSideApply/Diff · App-of-Apps · AppProject / RBAC · sync-wave ordering ·
EKS vs EMR-on-EKS · pod templates / node pinning · PVC / volumeClaimTemplates ·
Karpenter NodePools · ArgoCD vs Argo Workflows.
