# Side Projects

## Async4Ai

Async4Ai is a lightweight Go-based asynchronous task scheduler designed for
long-running, multi-stage workloads such as data processing and deep-learning
pipelines.

It separates a central task service from worker processes. The service exposes
APIs to create, query, update, and claim tasks, while workers periodically pull
pending tasks and run business logic concurrently.

### Core capabilities

- Persistent task lifecycle management in MySQL, including status, priority,
  context, and execution logs.
- Configurable scheduling rules per task type: polling interval, batch size,
  timeout, concurrency, and retries.
- Reliable execution: claimed tasks are marked as processing; tasks that exceed
  their processing timeout are recovered; failed tasks are retried after a
  delay; and worker execution is guarded against panics.

### Value proposition

Unlike a message queue, which primarily distributes messages, Async4Ai provides
end-to-end task visibility and operational control.

---

## Trading Workflow Application

I designed and built a full-stack trading workflow application that turns
investment theses into structured, auditable decisions.

### Product experience

On the frontend, I created a 3D graph interface in which theses are represented
as Nebulas and workflow stages as interactive Stars. I used progressive
disclosure to keep a complex financial workflow understandable and separated
live scenario exploration from committed trading decisions.

### Domain architecture

I kept the financial domain model independent from the UI. Kelly sizing,
Greek-based scenario analysis, portfolio construction, validation, and
attribution are implemented as reusable domain modules, while the frontend is
responsible for input collection, interaction, and visualization.

### Data and synchronization

For backend integration, I introduced normalization and adapter layers between
portfolio data and workflow objects. Positions are matched by stable account,
contract, and underlying identities, then aggregated into portfolio bundles.
The frontend supports automatic data population while allowing users to freeze
manually adjusted configurations.

I also implemented local-first editing, schema validation, revisioned snapshots,
and explicit remote synchronization so that user decisions remain responsive,
traceable, and recoverable.
