# Paperclip 的组织与运行记录

2026 年 12 月 12 日。本文依据 [Paperclip v2026.1207.0](https://github.com/paperclipai/paperclip/releases/tag/v2026.1207.0) 的[源码快照](https://github.com/paperclipai/paperclip/tree/89c6e38ad182962d6deb99f58580b822131316f2)、开发说明与测试文件。下文的测试数据指文件中构造的情境与断言，未运行测试。

一项工作刚刚从 A 转交给 B。任务详情里已经写着 B 的名字，运行记录里仍有 A 的进程，B 的收件记录处于等待状态。这三条信息可以同时成立。Paperclip 分别保存任务指派、运行占用和唤醒请求，三者各有自己的变化时间。

## 组织图里有几种关系

Paperclip 把公司用作组织范围。公司记录有默认责任人和 Agent 身份策略。Agent 通过 `companyId` 归属公司，通过 `reportsTo` 指向上级。组织图上的姓名、角色、职称与汇报关系来自这些记录。[核心概念文档](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/docs/start/core-concepts.md#L8-L34)将汇报关系描述为树。数据库中相应字段是允许为空的自引用，单看这个字段还无法确定树的所有约束如何执行。[公司字段](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/companies.ts#L5-L43)和 [Agent 字段](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/agents.ts#L17-L57)同时记录了组织身份与运行配置。

同一位 Agent 可以出现在多种关系中。[目标](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/goals.ts#L11-L26)有上级目标和目标负责人，[项目](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/projects.ts#L10-L23)有目标引用和牵头人，[任务](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/issues.ts#L28-L68)有父任务、目标、创建者、受派者和责任用户。沿 `parentId` 追溯工作分解，沿 `reportsTo` 追溯组织汇报，得到的是两条不同路径。目标负责人、项目牵头人、正在处理任务的 Agent 可以分别出现。

Agent 记录还分出几种时间尺度。`status` 保存当前状态，`lifecycleState`、`lifecycleHolds`、`lifecycleVersion` 和 `lifecycleOperation` 分别描述生命周期阶段、暂停事由、版本和进行中的管理操作。一次预算暂停可在 `lifecycleHolds` 留下 `budget`，该 Agent 的组织关系与历史任务仍有各自的记录。

## 一次唤醒如何进入收件记录

[架构说明](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/docs/start/architecture.md#L65-L81)将 heartbeat 描述为一次由触发事件启动的工作过程。调度服务接收事件，适配器启动或调用 Agent，Agent 读取任务并回写工作，适配器再收集输出、用量和会话信息。

`agent_wakeup_requests` 记载一次唤醒的来源、触发细节、事由、载荷、请求人、状态、幂等键以及可空的运行编号。`heartbeat_runs` 保存运行归属、任务引用、责任用户、运行状态和唤醒请求引用。两个方向都可以查到关联，但两类记录的数量并不总相同。见[唤醒请求定义](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/agent_wakeup_requests.ts#L14-L51)和[运行定义](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/heartbeat_runs.ts#L30-L66)。

评论到达时，处于忙碌状态的 Agent 可能已有一条等待处理的后续请求。在 [`enqueueWakeup` 的一条后续评论分支](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/queue.ts#L4951-L4974)中，调度器按指派标识和请求人寻找等待记录。命中后合并评论编号、去掉重复编号并增加合并次数。走新增记录的分支时，已被当前运行接收的内容标记为 `coalesced` 并关联该运行，未被接收的内容标记为 `deferred_issue_execution`，此时运行编号可为空。这段处理有特定的触发条件，不代表所有类型的消息都采用同一种合并方式。

[评论批处理测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/__tests__/heartbeat-comment-wake-batching.test.ts#L650-L712)保留了信息在几个视图里的形态。第二、三条评论先以两个编号出现在延迟请求的上下文中。第一轮结束后，测试读取第二轮的任务文本，检查第二条评论在第三条之前。评论仍有独立身份，唤醒记录承载一批输入，运行记录保留了当时交给 Agent 的文本快照。

## 认领任务时谁持有执行记录

`issues.assigneeAgentId` 表示任务指派给谁。`checkoutRunId` 标识认领任务的运行，`executionRunId` 记录当前占用执行位置的运行。三个字段在同一行中，更新时间受不同的业务路径影响。

[`checkout` 主路径](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/issues.ts#L13134-L13213)将预期任务状态、受派者和运行占用条件放进一次事务内的条件更新。满足条件时，任务转为 `in_progress`，写入受派者和相应运行编号。更新未命中时，函数重新读取当前任务。对于已有认领失效等情况，另有[旧认领接续逻辑](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/issues.ts#L13214-L13292)。因此概念文档所说的原子认领，在源码中还区分首次领取、相同运行和旧认领接续等分支。

[`claimQueuedRun` 内部的 `lockIssueExecutionClaim`](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/queue.ts#L1428-L1499)在公司与任务范围内锁定任务行。读取的内容包括受派者、任务状态版本、两个运行编号和待交接记录。对于有关联的前序运行，还会查看其终态、是否仍在执行以及资源清理是否完成。已经被独立的新运行取代的前序运行另有处理分支。

### 一次改派与领取同时发生时的记录变化

下面按[改派处理代码](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/queue.ts#L4354-L4433)和同版本测试重建事件顺序。这里的 A 和 B 为测试中的开发者与审核者。

1. 任务已经改派给 B，A 的旧运行仍占用任务的执行位置。B 收到唤醒请求，队列读到 A 的运行状态为 `queued`。
2. 在没有人工保留执行位置的条件下，队列准备取消 A 的旧运行。更新同时匹配旧运行编号及刚才读出的状态。
3. 若 A 的状态保持 `queued`，更新命中。旧运行被写为 `cancelled`，原因码为 `lock_released_on_reassignment`，关联唤醒请求也随之取消。[排队分支的测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/__tests__/heartbeat-lock-release-on-reassignment.test.ts#L323-L372)特意占满 B 的并发位置，因而能观察到 B 的新运行仍在排队。
4. 若 A 已在两次数据库操作之间进入 `running`，取消条件匹配零行。[竞态测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/__tests__/heartbeat-lock-release-on-reassignment.test.ts#L248-L321)以顺序写入模拟这段时间差，断言旧运行保持运行中，执行位置仍指向 A。另一个[已在运行的分支测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/__tests__/heartbeat-lock-release-on-reassignment.test.ts#L185-L246)记录 B 的请求处于 `deferred_issue_execution`。

第四步的模拟只覆盖指定的交错顺序。两个测试分别观察更新条件和后续等待状态，未测量真实并发下各顺序的出现频率。

## Case 如何保留跨阶段的交接历史

[开发说明](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/doc/case-handoffs.md#L1-L25)称 Cases 为实验性功能。一宗 Case 可以围绕同一个普通任务经历多个阶段。[Case 表](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/packages/db/src/schema/cases.ts#L27-L55)以 `workIssueId` 关联主要任务。该字段可以为空，非空时有唯一索引。Case 的阶段、状态、交接版本与任务状态各自保存。

[交接服务](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/case-handoffs.ts#L517-L542)把本轮工作流信息、来源和目标 Agent、阶段、说明、幂等键、输入指纹与唤醒请求编号写进交接记录，并提升 Case 的 `handoffVersion`。有来源运行时，新记录初始为 `awaiting_release`。没有来源运行时，初始为 `pending_dispatch`。因此“接受交接请求”和“向接收者投递”能在历史中分别识别。

[校正轮次测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/case-handoffs.test.ts#L433-L468)为同一任务构造了多轮交接。两个并发请求基于相同的预期版本提出转交，其中一个成功。工作随后进入核验阶段又退回实施阶段。最终仍只有一条任务，交接版本为 4。用任务总数无法还原实际转手次数。

[等待执行释放的测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/case-handoffs.test.ts#L469-L488)展示了另一段时间差。测试把来源运行设为 `succeeded` 后，投递次数仍保持不变。写入 `recordCaseHandoffExecutionReleased` 的释放记录、重建投递工作进程后，接收方才被唤醒，原任务指向新受派者，两个运行编号清空，交接记录变成 `delivered`。这里的“已投递”描述接收方获知工作的阶段。

## 金额什么时候成为账目

[`reserveRunBudget`](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/budget-reservations.ts#L92-L132)在调用提供方之前，按公司、项目、Agent 和运行查验预算与已有预留。预留表示尚未结算的占用。[`recheckRunBudgetReservationInTransaction`](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/budget-reservations.ts#L32-L77)还检查取消记录、预留状态、恢复租约和当前策略。预留额来自估算，提供方最终报告的金额可以不同。

[运行中用量测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/__tests__/budget-live-attempts.test.ts#L56-L75)中有一个具体例子。初始用量尚无完整报价，实时估计为 100.2 美分，账本没有费用事件，岗位已出现预算暂停标志。完整回执把本次费用确定为 80 美分，入账后实时估计归零，账本增加一笔 80 美分的费用，预算暂停随后解除。两个数字先后描述同一次用量，最终账本中只有一笔记录。

预算暂停也有单独的投递记录。[`cancelBudgetScopeWork`](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/run-control.ts#L1910-L1958)在事务中处理未执行的唤醒请求，为范围内的运行写入取消意图，再将待发送的停止请求交给提供方。[测试中的五条运行](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/budget-cancellation.test.ts#L64-L113)一度仍为 `running`，但已经有 `startupCancellation`。停止得到应答后才出现 `executionCancellation.state = acknowledged`。[另一条测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/budget-cancellation.test.ts#L304-L321)保留了状态已经是 `cancelled`、仍待确认停止的记录。

## 结束之后仍在变化的记录

运行结束后，执行环境的租约可能仍然有效。[`retryTerminalRunLeaseRelease`](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/recovery.ts#L1680-L1711)读取租约元数据中的重试时间、运行终态、控制者和收尾工作者的租约截止时间。等待尚未到期时，记录下一次处理时间。调用释放后，函数重新读取租约状态。

[释放失败与恢复测试](https://github.com/paperclipai/paperclip/blob/v2026.1207.0/server/src/services/heartbeat/run-control.test.ts#L921-L973)模拟提供方持续不可用。失败原因、尝试次数、首次失败时间和下一次重试时间保存在租约相关记录里。测试随后恢复提供方响应，租约转为 `expired`，岗位生命周期操作上原有的重试时间随之清除。
