# Side Projects

## Async4Ai / AsyncTaskScheduler

### 项目定位

这是一个用 Go 实现、以 MySQL 保存任务状态的轻量异步任务框架。中心服务提供
HTTP 接口来创建、查询、更新和领取任务，worker 定期批量领取，并调用注册的业务处理器。
任务可以保存当前阶段和上下文，在多轮调度中继续推进。

与 Celery 有重叠的是异步任务执行和管理这一层；当前实现采用数据库轮询，
没有使用 RabbitMQ。可以用“精简的任务框架”帮助理解，但不能据此声称拥有
Celery 的完整能力或成熟度。

事实范围：以下以当前仓库源码为依据，未做运行验证或性能测试。
视频转码是解释设计的应用示例，仓库实际提供的是 `LarkTask` 示例，
没有实现视频转码、GPU 调度或自动工作流编排。

### 中文口语介绍：用视频转码解释（约 1–2 分钟）

> 我做了一个轻量的后台任务框架，主要解决一个流程分几步执行时，怎么保存进度、
> 查询状态，以及失败后怎么继续处理。
>
> 可以拿用户上传视频举例。上传后，后台还要转码、生成封面、保存处理结果，
> 最后把视频标记成可播放，整个过程可能需要一两分钟。
>
> 网站先通过 HTTP 接口创建一个任务，把视频地址等信息存进 MySQL，并拿到任务 ID。
> 用户不用一直等着，前端之后可以根据这个 ID 查询处理状态。
>
> 后台 worker 隔一段时间来领一批任务。拿到某个任务后，它先读取当前阶段和上下文，
> 再调用业务代码做这一步。例如转码完成后，把下一阶段改成“生成封面”，
> 同时保存转码产物的地址。只要业务代码还没标记整个任务完成，框架就把它放回待处理状态，
> 下一轮再继续。
>
> 这样，如果转码结果和进度已经保存，而生成封面时失败了，重试就可以从生成封面继续，
> 不必重新做一遍转码。阶段说明“接下来做什么”，上下文保存“接下来需要用什么”。
> 这些阶段怎么转换，需要业务代码定义，框架负责保存并在下次执行时恢复这些信息。
>
> 这个设计适合允许几秒等待的后台流程。当前版本有基本的失败重试和超时回收，
> 但多 worker 领取互斥、真正的并发上限，以及部分调度字段还需要完善。

### 视频例子里的阶段、上下文和执行过程

下面假设一次 `HandleProcess()` 完成一个阶段。这是业务处理器的写法，框架不会自动拆分步骤。
轮询每 10 秒、每批领取 5 个也只是配置示例，不代表固定值或并发上限。

| 一轮执行 | 业务处理器做什么 | 本轮成功后保存什么 |
|---|---|---|
| 转码 | 读取原视频，生成转码产物 | 下一阶段 `generate_thumbnail`；转码产物地址 |
| 生成封面 | 根据视频生成封面 | 下一阶段 `publish`；封面地址 |
| 发布 | 将视频和封面地址写入业务记录，使其可播放 | 整个任务状态 `SUCC` |

上下文可以包含 `video_id`、原文件地址、目标编码参数、转码产物地址和封面地址。
大文件放在对象存储等持久存储里，任务记录只保存地址和必要的元数据。

任务状态与业务阶段是两回事：

- **状态**说明任务是否可领取、正在执行或已经结束：`PENDING`、`PROCESSING`、`SUCC`、`FAILED`。
- **阶段**说明业务流程进行到哪里，例如 `transcode`、`generate_thumbnail`、`publish`。

```text
创建任务：PENDING，阶段 transcode
    ↓ worker 领取
PROCESSING → 执行转码 → 保存产物地址和下一阶段
    ↓ 本轮完成，但整个任务尚未完成
PENDING，阶段 generate_thumbnail
    ↓ 后续轮次继续
生成封面 → 发布 → SUCC
```

这里“保存进度”指保存业务检查点，不是恢复进程内存，也不是自动从转码到一半的位置继续。
只有转码产物和阶段都已持久化，后续执行才能据此跳过转码。
如果转码已完成但阶段保存前进程崩溃，仍可能重做；业务需要用稳定的产物路径、
存在性检查或幂等键处理重复执行。

如果一次转码可能超过框架的处理超时，更合适的接法是提交给外部转码服务，
保存外部 job ID，后续轮次查询状态并收集结果。直接在 worker 里运行转码，
则需要合理设置超时并补充执行隔离、续租和取消机制；当前框架不会自动终止超时任务。

### 给分布式 SDE 的英文口语版（约 1 分钟）

> I built a lightweight asynchronous task framework in Go, backed by MySQL.
> It has an HTTP service for creating and tracking tasks, and workers that poll
> for batches of pending work.
>
> A useful example is a video processing pipeline: transcode the video, generate
> a thumbnail, and publish the result. The application defines those stages.
> After each step, the worker saves the next stage and the context, such as the
> output file location. If the overall task is still unfinished, it becomes
> pending again so a later execution can continue from the saved stage.
>
> That means a thumbnail failure doesn't have to repeat a transcode whose output
> and progress were already persisted. The main value is keeping business
> progress durable and queryable across executions.
>
> The current version has basic retries and timeout recovery, but concurrent
> claiming isn't atomic yet, and batch size doesn't enforce an in-flight
> concurrency limit. Those are areas I'd harden before production use.

### 实现事实与面试边界

| 主题 | 当前实现 | 口语中怎么准确表达 |
|---|---|---|
| 服务与 worker 分离 | HTTP API 管理任务，worker 轮询并按任务类型调用处理器 | “任务记录集中保存，业务执行放在 worker 里。” |
| 阶段和上下文 | MySQL 保存 `TaskStage`、`TaskContext`；处理器自行决定阶段转换 | “支持保存业务检查点，流程由业务代码推进。” |
| 多轮执行 | `HandleProcess()` 返回后，若状态仍是 `PROCESSING`，框架将其改回 `PENDING` | “这一步成功不等于整个任务完成；业务要显式标记成功。” |
| 执行记录 | 保存最近一次及有限的历史调度信息，包括耗时和错误 | “可以查看近期执行信息”，不称为完整审计日志系统。 |
| 批量与并发 | 可配置轮询间隔和领取批量；每个任务启动 goroutine，批次可以重叠 | “支持并发执行，但尚未实现运行中任务数量的硬上限。” |
| 领取互斥 | 先查询 `PENDING`，再按 ID 批量更新；主路径没有原子领取或 owner 校验 | “目前存在并发重复领取的窗口。” |
| 业务失败 | `HandleProcess()` 返回错误时计数，达到上限后标记失败；零次重试表示不重试 | “有基本的错误重试逻辑。”不声称所有故障都受同一重试上限控制。 |
| 延迟重试与优先级 | 有字段和计算，但 `FillTaskModel()` 遗漏 `OrderTime`、`Priority`，没有完整落库 | 作为待修复机制，不列为已经验证可用的能力。 |
| 超时回收 | 服务端根据 `modify_time` 找出超时的 `PROCESSING` 任务，改回 `PENDING` | “允许重新领取，但不会停止旧执行，也没有自动心跳或防止旧执行回写的版本校验。” |
| panic | worker 执行路径有 `recover` 和日志，但不等同于普通错误的重试计数流程 | “有 panic 捕获”，不说“所有失败都能可靠恢复”。 |
| 多阶段编排 | 处理器中自行编写阶段判断；示例使用 `switch` 和 `fallthrough` | 不声称有 DAG、自动依赖解析、并行分支汇合或 AI 专用调度。 |

### 常见追问：为什么这样做、还缺什么

**为什么需要持久化，任务只有一两分钟？**

关键是重做的成本和重复操作的影响。转码已经花了 80 秒，生成封面失败时，
希望从保存好的检查点继续。进程重启后，也希望仍能查到任务状态和产物位置。

**为什么不直接用 RabbitMQ？**

RabbitMQ 可以承担排队和消息投递，但消费者仍需定义业务阶段、保存中间产物和提供查询。
这个项目把这些任务管理接口与 worker SDK 放在一起，并用 MySQL 同时保存待处理任务和进度。
这是采用数据库轮询的实现选择，不代表 MQ 不能构建同样的系统。

**为什么不直接用 Celery？**

这是一个范围较小的 Go 实现，可以直接看清并修改任务生命周期逻辑。
当前仓库没有证明它比 Celery 更快，也没有体现 AI 工作负载的专用优化。
是否值得自行维护，要结合语言栈、部署依赖和所需能力判断。

**能保证只执行一次吗？**

不能。当前领取有竞争窗口，超时回收也可能与旧执行重叠。
即使补上原子领取，外部操作成功、状态回写失败的窗口仍然存在。
发布视频等副作用需要按 `video_id` 等稳定标识做幂等处理，不能只依赖任务状态。

**如果继续完善，优先做什么？**

先修复调度字段落库，再实现原子领取和有界并发。对长步骤增加租约续期，
并用领取版本校验拒绝旧执行的回写；业务侧仍需幂等。
最后通过并发领取、进程退出、超时和回写失败等场景验证恢复行为。
这些是后续改进方向，不是当前已经具备的能力。

### 源码定位

- [worker 调度、执行、重试和状态回写](../AsyncTaskScheduler/worker/src/tasksdk/schedule.go)
- [任务接口、上下文恢复和序列化](../AsyncTaskScheduler/worker/src/tasksdk/task_interface.go)
- [实际示例 LarkTask](../AsyncTaskScheduler/worker/src/main.go)
- [领取接口](../AsyncTaskScheduler/flowsvr/src/ctrl/task/hold_tasks.go) 与 [数据库查询和更新](../AsyncTaskScheduler/flowsvr/src/db/task.go)
- [超时回收](../AsyncTaskScheduler/flowsvr/src/rtm/rtm.go)
- [字段转换](../AsyncTaskScheduler/flowsvr/src/ctrl/ctrlmodel/model_convert.go) 与 [任务更新接口](../AsyncTaskScheduler/flowsvr/src/ctrl/task/set_task.go)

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
