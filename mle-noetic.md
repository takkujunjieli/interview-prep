# Interview Cheat Sheet — Noetic (AI Novel Platform)

Two résumé bullets, two stories, written to be **spoken out loud**. Read the
walkthrough at talking speed; the em-dashes and line breaks are breath points.
Drop to the probe answers only if pushed. Guardrails keep you honest under fire.

---

## §0 — 30-second product frame

Lead here if they open with "tell me what you built." Frame the product, land the
two-repo split, then pivot into a story.

**Say it out loud:**

> Noetic is building a Chinese AI-native fiction platform — you read interactive
> adult novels the AI generates and personalizes on the fly, with no prompt-writing:
> you just tap tags and choices and the next scene streams out. I built it 0→1 — a
> Spring Boot backend, and a web PWA built with React, TypeScript, Vite,
> `vite-plugin-pwa`, and Workbox, with the generation engine at its core. And because
> generation *is* the product, I split "which model runs it" into its own
> model-evaluation-and-serving system, so we can move off third-party APIs onto a
> self-hosted, uncensored, Chinese-capable model. So there are two halves: the
> product, and the model infrastructure that feeds it.

---

## Story 1 — Making prompt-free generation feel instant

**Spoken walkthrough (~90 sec) — the constraint, then the three moves:**

> The product constraint drove everything: it's prompt-free and has to feel instant —
> you tap a tag and the next scene should start streaming right away. My first design
> was a sequential four-agent pipeline — one agent writes the outline, hands it to the
> next that writes the prose, then rendering, then selection. Two things about that
> were wrong, and closing them is the part I'm proud of.
>
> The first was **latency**. Outline-then-prose as two serial LLM calls means two full
> round-trips — you wait for the whole outline to finish before the prose call even
> starts, and that stacks up five to ten seconds before the reader sees a word. So I
> merged them into a **single structured call**: one prompt where the model first
> writes a concealed outline block, then streams the prose block right after, and I
> parse the two by tag. That removes a whole serial round-trip, and the prose streams
> to the front-end over SSE as it's generated. I kept the two-stage version as a
> switchable engine — splitting them back apart is sometimes what you want, and I'll
> come back to why.
>
> The second was **coupling**. In that pipeline each agent consumed the previous one's
> output directly — peer-to-peer — so the whole thing was fragile: reorder a step, add
> an agent, or retry a failed one, and you're rewiring function signatures. So I moved
> to a **Blackboard** design — one shared Story State holds the tags, choices,
> character profiles, and latest text, and every agent just reads and writes *that*
> instead of talking to each other; the orchestrator only sequences them. Now agents
> are decoupled, and any failure is reproducible — I can dump the state as JSON and
> replay exactly that step. The honest trade-off is that coupling doesn't vanish, it
> moves to the shared schema — it can become a god-object, and async readers can race
> on it — so I keep the state typed, give each agent ownership of its fields, and hand
> async readers a frozen snapshot.
>
> The third move falls out of the Blackboard: **illustration**. Images are slow — five
> to fifteen seconds — and the reader's already reading, so I made the Illustrator an
> async agent: it reads the finished scene text off the state, queues the image in the
> background, and it pops into the UI later without ever blocking the text stream.

**If they probe (say it out loud like this):**

- *"Blackboard — did you actually build it, or is it a design doc?"* →
  > I architected it in the ADR and built the latency-critical path — the merged single call and the SSE streaming are real. The full shared-state object and the async agents are the next build steps; I'm honest about that split.

- *"Why Blackboard instead of agents passing context directly?"* →
  > Decoupling and reproducibility. One shared state means adding, removing, or reordering an agent doesn't rewire anyone else, and any failure replays from a single state-JSON dump — peer-to-peer can't do that, the intermediate state is scattered across call frames. The trade-off is that coupling moves onto the shared schema, so I keep it typed, with per-agent field ownership and frozen snapshots for async readers.

- *"Single call vs multi-agent — isn't that a contradiction?"* →
  > Multi-agent is about separating responsibilities; but the latency-sensitive outline-and-prose step shouldn't be *two serial LLM calls*, so I merged just those two into one structured prompt. The other roles — the fast tag router, the async Illustrator, the Memory Archiver — stay independent agents. That trade-off is the whole point of "low-latency multi-agent."

- *"What did the LLM pipeline actually involve?"* (this is your strongest fully-built evidence) →
  > A real model-selection funnel to self-host an uncensored, Chinese-fluent, commercially-usable model in place of a third-party API. I benchmarked seven open-weight models across five base families on domain rubrics — prose, structured output, safety boundary — with hybrid grading: programmatic checks plus an LLM-as-judge, using one fixed judge so the scores are comparable, then a neutral-judge cross-check for bias. Finalists were Qwen3-8B, Qwen2.5-14B, and Mistral-Nemo. That's real model engineering, not just calling an API.

- *"The Safety agent — where does it sit relative to the SSE stream?"* →
  > That's the open trade-off. A pre-stream gate adds latency before the first token; a post or inline gate risks streaming text you then have to retract. And over-blocking legitimately-allowed content — false positives — is the real risk, which is exactly the allowed-versus-blocked boundary my model eval scores. The YAML policy engine already ships as a service; promoting it to a pipeline agent is the remaining work.

- *"Why is the Refinement pass a user toggle?"* →
  > Because a polish pass needs the *full* text, so high-quality mode gives up instant streaming and costs an extra LLM call. Making it a fast-versus-quality toggle puts that latency-versus-quality trade-off explicitly in the user's hands, instead of me guessing.

- *"How would you measure the latency win?"* →
  > TTFT — time to the first content token — and end-to-end P50/P95, before and after merging the calls. The ~40% I'd quote is a design estimate from removing one serial round-trip, not a benchmark yet — I'd want the real numbers.

- *"How would you make this reliable, maintainable, and scalable?"* →
  > **Reliable:** Give every generation an idempotent job record and a versioned `StoryState` snapshot, so a failed step can be retried or replayed without duplicating a chapter. Make SSE resumable with a generation ID and event sequence IDs, so a dropped browser connection does not lose generated text.
  >
  > **Maintainable:** Keep the Blackboard schema typed and versioned, and give every agent explicit ownership of the fields it may write. Async agents receive frozen snapshots rather than mutating shared state directly.
  >
  > **Scalable:** Keep Spring Boot API nodes stateless; put ephemeral task/session state in Redis and durable story state in PostgreSQL. Put slow work such as illustration and memory archiving on a queue, so it can scale independently without delaying the text stream.

**Guardrails (don't overclaim):**
- Built = the merged single-call generator, SSE streaming, the switchable engines, and the model-selection pipeline. Designed / roadmap = the full Blackboard object, the async Illustrator, and the Safety + Refinement agents — say "designed," and lean on the point that they slot in *because* of the Blackboard.
- "~40% latency" is a **mechanism + estimate** — "removes one serial round-trip," never a measured benchmark.

---

## Story 2 — Making the story remember you across sessions

**Spoken walkthrough (~60 sec):**

> This one's about continuity — an interactive novel is read across many sessions, over
> days, and it has to remember you: where you are, what you chose, what you like. The
> naive answer — stuff the whole history into every generation, or re-summarize every
> turn — is too slow and too expensive on the hot path. So I designed a **two-tier
> memory**.
>
> Short-term memory lives right on the in-memory Story State — recent choices, current
> tags, character profiles — read and written every single turn, and thrown away when
> the session ends. It's cheap because it never touches the database, and that's what
> keeps generation fast.
>
> Long-term memory is the opposite — written only at **milestones**. When a chapter or
> the session ends, a Memory Archiver fires once, summarizes your run of choices into a
> compact user "persona," and saves that to the database. Next time you come back, we
> load the persona to seed the new session — so the story continues coherently and gets
> more personalized the more you read, without paying summarization cost on every turn.
>
> The honest trade-offs: summarizing is lossy — it can drop a detail that matters later —
> the milestone boundary is a recency-versus-cost call, since a mid-session crash might
> not persist, and we're storing adult-content preferences, which is sensitive data with
> retention and deletion concerns. So the persona is structured and time-decayed, I keep
> a few raw key events alongside the summary, and I force an archive at session end.

**If they probe (say it out loud like this):**

- *"Why summarize at milestones instead of every turn?"* →
  > Cost and latency. Summarizing is an extra LLM call and a DB write — doing it every turn would tax the hot interactive path for no benefit, because within a session the short-term state already has everything. Milestones are the natural point to "settle the books" once.

- *"What if short-term and long-term disagree — say the user just changed taste?"* →
  > Newest intent wins: the in-session short-term state overrides the stored persona, and the stable preferences get written back at the next milestone. The persona is a prior, not an override.

- *"You're persisting adult-content preferences — isn't that a liability?"* →
  > Yes, and I treat it as sensitive data — retention limits, a deletion path, encryption at rest. It's also one of the reasons self-hosting the model matters: that data shouldn't be leaving to a third-party API in the first place.

**Guardrails (don't overclaim):**
- This tier is the **least built** of the three — mostly designed, with a data-model scaffold (session storage, preference embeddings). Say "designed," and that the archiver logic is the next build step.

---

### Telling order

Lead with **Story 1** — it's the architecture story and the single-call + SSE path is
actually built. On an ML / LLM panel, pivot fast to the **model-selection pipeline**
probe under Story 1 — that's your most complete, rigorous, fully-backed work. On a
systems / backend panel, push the Blackboard decoupling. Story 2 rounds out product
thinking. Whatever the bullet, always be ready to **drop from the story to one
concrete file** — that's what makes it credible.

---

## Appendix — Résumé mapping + honesty traffic-light

**Bullet 1 — "Built a personalized AI novel generation platform 0→1, designing system architecture and LLM pipelines."**
- Platform: `your-novel` — `docs/architecture/System_Architecture.md`, `PRD`, `backend/` (Spring Boot auth/content/generate/health APIs + Spring Data JPA), `frontend/` (React + TypeScript + Vite PWA, with `vite-plugin-pwa`/Workbox for the service worker and offline caching).
- LLM pipeline: `llm-local-service` — model-selection funnel + OpenAI-compatible serving (executes `your-novel` ADR-0002 Phase 2).

**Bullet 2 — "Low-latency multi-agent … Blackboard … single-call … async multimodal."**
- Design: `your-novel/docs/decisions/ADR-0004` (Blackboard `StoryState`, agents, ~40% estimate).
- Built: `GenerationService` (merged single-call parsing); `GenerationController` + `SseEmitter` (SSE streaming); `GENERATION_ENGINE=simple|agent` switch.

**Bullet 3 — "Session-aware memory … short-term … milestone-based long-term."**
- Design: ADR-0004 `Memory Archiver` + `StoryState`; scaffold in `docs/data/Data_Model.md`.

| Claim | Level |
|---|---|
| Platform 0→1 (Spring Boot + React/TypeScript/Vite PWA), system architecture | 🟢 Built |
| Merged single-call outline+content + SSE streaming | 🟢 Built |
| Switchable engines (`GENERATION_ENGINE=simple\|agent`) | 🟢 Built |
| Model-selection & evaluation pipeline | 🟢 Built (full data) |
| YAML safety policy service | 🟢 Built |
| Full Blackboard `StoryState` object | 🟡 Designed / partial |
| Async Illustrator · Memory Archiver · Safety + Refinement agents | 🟡 Designed (ADR-0004 roadmap) |
| "~40% latency reduction" | 🟠 Estimate, not benchmarked |

**Golden phrasing:** "I architected the system and implemented the latency-critical path; the async multimodal and long-term-memory agents are the next build steps per our ADR."
