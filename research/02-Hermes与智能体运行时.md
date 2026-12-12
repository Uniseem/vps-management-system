# Hermes Agent 的身份、会话与运行历史

2026 年 12 月 12 日。源码与测试取自 [Hermes Agent v1.0.2](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.2) 对应的[仓库快照](https://github.com/NousResearch/hermes-agent/tree/750c82d8c6ea29fe0d431cd71d4baef86692eb64)。在线文档描述功能，源码呈现特定版本的处理分支。下文提及的测试均为阅读上游测试文件所见的条件和断言，未运行这些测试。

Hermes 的一次对话会留下多种记录。一名 Agent 可以拥有多段会话，一段会话可以先后接收多条输入，同一条输入又可能因网络重试而多次抵达。创建请求、等待处理的输入、实际运行和最终回执各自拥有标识。它们的生命周期只在部分时间重合。

## Agent 的长期身份

[Agent 与 profile 文档](https://hermesagent.com/docs/user-guide/profiles)把一名 Agent 描述为一份独立的 Hermes 数据目录。目录中包含配置、角色说明、个人记忆、技能、定时任务、会话和状态数据库。命令行仍保留 profile 这个名称。进程退出后，目录可以继续存在。重新启动时，运行进程由目录恢复配置和已有资料。

`HERMES_HOME` 控制 Hermes 数据所在的位置。主机安装方式下，工具子进程仍可能继承操作系统用户原来的 `HOME`。某些登录信息也可能通过共享或继承方式取得。因而“资料属于哪个 Agent”“子进程以哪个系统用户运行”“请求使用哪个模型账号”各有独立的来源。

[Python 库接口](https://hermesagent.com/docs/guides/python-library)以 `AIAgent` 为入口，调用方可通过 `run_conversation` 提交对话。[API Server](https://hermesagent.com/docs/user-guide/features/api-server)则公开 HTTP 方法，允许外部调用者提交输入、查询运行和订阅进度。[路由表](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server.py#L55-L70)还列有运行审批、停止、补充引导和恢复未知状态等方法。具体可用方法随运行模式及能力声明变化。

## 同一条请求如何被辨认

### HTTP 请求凭据与运行去重

调用方提交 `POST /v1/runs` 时可以携带 `Idempotency-Key`。在普通 API 入口，[`_run_idempotency_scope`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L457-L473)根据 profile 和认证信息计算作用域。房间成员使用的另一条路径则从房间、成员、目标 profile 和所属网关等信息构造作用域。

[请求指纹](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L745-L752)还包含请求体与网关会话键。`run_idempotency` 的[表定义](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_run_idempotency.py#L84-L101)以作用域和幂等键为联合主键，在同一行中保存请求指纹、运行编号、状态和时间等信息。请求重到时，处理程序先查询记录，随后通过[预留操作](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L850-L905)处理并发创建。指纹相同时，接口可返回原运行编号并标记为重放。指纹冲突时，[响应代码](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L587-L604)返回 HTTP 409。

[并发重复请求测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L1639-L1672)向模拟服务同时提交八份相同请求。测试断言八个响应均为 202、运行编号只有一个，模拟对话执行一次。[另一条测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L1821-L1852)保持正文和幂等键相同，但改变 `X-Hermes-Session-Key`，第二次请求得到 409。两段输入文字完全相同，仍可以得到不同的请求指纹。

### 会话接收记录

在由统一会话管理器负责的运行路径中，输入还进入 `session_admissions`。一次 admission 表示会话已经接受的一条输入。[`admit_session_input`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/persistence/sqlite/authority/_admission_store.py#L63-L112)按提交主体、目标会话、请求编号查找既有记录。它另存输入摘要、载荷、提交意图、接收编号、当前管理者任期和初始状态 `queued`。输入已经被接收时，函数会先核对原有内容。

这两类记录回答的事实各不相同。HTTP 去重记录解释重复提交时返回了哪个运行编号。会话接收记录解释那条输入在对话中的位置和处理进度。[`run_admission`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_authority_runs.py#L52-L64)负责把对外的运行编号定位到接收记录。普通运行按请求编号定位，部分流式请求通过当前进程保留的别名定位。

### 队首的领取与代次

[`claim_session_input`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/persistence/sqlite/authority/_admission_store.py#L152-L188)在同一次写操作中核对管理者任期，检查会话是否已有正在处理或结果未知的输入，以及尚未结束的工作进程。遇到未知状态会返回 `unknown_execution`，已有活动工作时暂不领取。

领取发生时，数据库按序号取出状态为 `queued` 的第一条记录。若调用方此前验证过某个队首编号，此刻的队首却已变化，函数会返回未领取。成功时，会话的 `runtime_generation` 递增，接收记录写入这个代次并转为 `started`。领取结果还带有当时最大的消息编号，后续结算据此识别本轮新写入的会话文本。

这里的 `owner_epoch` 标识管理者任期，`generation` 标识会话内的执行代次，`seq` 保存输入次序。三个数字描述不同的事件。

## 外部看到的运行状态

[`run_projection`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_authority_runs.py#L67-L98)汇总接收记录、已保存的结果、实时进度和待处理的交互请求，形成状态查询的响应。接收记录处于 `started` 时，外部可看到 `running`。若此刻有尚待答复的审批，响应中的状态会呈现为 `waiting_for_approval`。接收记录依旧处于处理阶段。

终态也经过转换。例如，一轮输入已经处理完并保存结果，但结果标明 `partial` 或 `completed=false`，外部运行可显示为 `failed`。[`terminal_run_status`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L268-L287)保留部分完成、中断、退出原因等字段。一次处理结束以后，对结果是否完整仍有明确的记录。

### 停止请求与完成回执的交错

[HTTP 停止入口](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L1546-L1576)会依据运行归属选择处理路径。在统一会话管理路径中，[`stop_run`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_authority_runs.py#L139-L168)区分了三种时刻。

- 输入仍在排队时，可以直接取消排队记录。若读取后恰好被领取，原来的取消会因代次改变而失败，函数重新加载同一条记录。
- 输入已经开始时，请求针对当前代次发出中断，返回 `stopping`。
- 输入处于 `unknown` 时，普通停止操作返回 `unknown_execution`。另有处理未知结果的入口。

在进程内运行的[一条模拟测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L1346-L1393)里，模拟 Agent 已经开始工作，但尚未返回。客户端发出停止请求，接口返回 200，服务仍保留活动任务和状态 `stopping`。此后模拟 Agent 返回完整结果。测试最终断言为 `completed`，输出仍然存在。这个例子中的 200 记录停止请求被接收的时刻，执行结果在稍后才确定。

### 进度流和去重记录的保留时间

未被订阅的事件流缓存达到保留期限后，[清理函数](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_runs.py#L1599-L1624)会释放传输记录。如果后台任务仍在执行，活动控制状态可继续存在。[模拟缓存过期的测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L1193-L1248)在清理后仍能找到运行中的任务、待审批对象和占用的并发位置。

[在线文档](https://hermesagent.com/docs/user-guide/features/api-server)将运行幂等键的常规保留期概括为最后一次状态更新后的 24 小时。该版[清理函数](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_run_idempotency.py#L187-L205)还会读取已确认时间、特定保留期限与已保存的终态。常规期限经过后，活跃记录仍能保留。[时间推进测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L1714-L1751)在同一时刻写入一条运行中记录和一条已完成记录，越过期限后，前者仍能重用，后者已被清除。

### 重启之后的未知状态

[`recover_session_inputs`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/persistence/sqlite/authority/_admission_store.py#L364-L375)把旧任期里已经启动但未能结算的输入标为 `unknown`。同一会话中排在后面的输入仍处于队列中。当前序结果未知时，领取逻辑暂停向后推进。

[未知状态处理入口](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/platforms/api_server_authority_runs.py#L171-L190)接收原接收编号和执行代次。[存储层的结算逻辑](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/persistence/sqlite/authority/_admission_store.py#L391-L426)会再次核对代次。对于旧管理者失联、缺少最终答复的输入，结算结果通常为 `interrupted`。另有一种情形是当前管理者已经拿到模型答复，只是写入结算时失败了。若[保存的答复](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/gateway/session_authority.py#L1166-L1198)仍属于当前任期，恢复时可以连同结果一并提交。

[重启测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_authority_unknown_resolution.py#L28-L121)构造了前后两条输入。旧管理者领取第一条后退出，新管理者看到队首为未知、后一条仍在排队。确认前一条中断后，后一条开始执行。再次提交同一份确认得到先前的回执，后一条没有再次运行。这个测试覆盖了会话输入和回执的变化，未观测任何外部工具的实际副作用。

## 工具目录如何形成

[工具初始化](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/agent/agent_init.py#L921-L951)读取启用和禁用的工具组，形成会话可见的工具定义。[工具组选择逻辑](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tools/toolsets.py#L590-L611)区分未指定工具组与显式提供的工具组，在部分看板调度路径上还会附加工作交接工具，最后再移除禁用项。

[平台的 MCP 服务合并逻辑](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tools/toolsets.py#L992-L1013)会考虑是否指定服务名、是否允许默认服务以及 `no_mcp` 标志。具体服务还有自己的[工具过滤器](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tools/mcp/models.py#L362-L400)。声明空的 `include` 列表时，过滤器不允许任何名称。未声明过滤条件时可以保留全部名称。允许清单和排除清单同时出现时，解析器先处理允许清单。

[Tool Search](https://hermesagent.com/docs/user-guide/features/tool-search)把部分工具说明延迟到检索阶段才提供给模型。完整的注册目录、当前会话可查询的工具和第一次模型请求携带的工具描述，因而可能呈现不同的规模。

该版 [`pyproject.toml`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/pyproject.toml#L437-L450)和[依赖锁文件](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/uv.lock#L3175-L3185)记录了可选 MCP 依赖 [Python SDK 2.3.0](https://github.com/modelcontextprotocol/python-sdk/releases/tag/v2.3.0)。[2026-07-28 的协议变更](https://modelcontextprotocol.io/specification/2026-07-28/changelog)把版本和能力信息放在每个请求中，由 `server/discover` 发布服务端能力。[工具规范](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)规定了工具名、参数结构、结果和行为注解的含义。[传输规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports)描述消息的传递方式，[授权规范](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)描述访问令牌与目标资源的关系。依赖清单能说明此次发布选择的 SDK 版本，无法显示某次实际连接协商出的完整能力。

## 私人记忆与技能的变化

[内置记忆](https://hermesagent.com/docs/user-guide/features/memory)由两份可编辑的长期记录组成。`MEMORY.md` 保存 Agent 的环境知识与经验，`USER.md` 保存用户偏好和沟通习惯。两份内容在会话开始时形成系统提示快照。会话中途的修改会写入文件，记忆工具也能读到新内容，但本轮已经拼入系统提示的快照保持不变。达到字符上限时，增加内容的操作可以失败，已有记录仍被保留。

[外部记忆提供者](https://hermesagent.com/docs/user-guide/features/memory-providers)提供额外的跨会话存储。在线文档描述的配置允许同时激活一个外部提供者，与内置记忆共存。[上下文压缩](https://hermesagent.com/docs/developer-guide/context-compression-and-caching)处理较长会话中的历史文本，可涉及摘要模型和降级摘要。因而一个会话恢复后，长期记忆文件、历史消息和压缩摘要可能保留同一事件在不同时间形成的描述。

[技能系统](https://hermesagent.com/docs/user-guide/features/skills)采用按需展开的文档形式。[Agent Skills 规范](https://agentskills.io/specification)以 `SKILL.md` 保存元数据和正文，并允许附带脚本、参考资料与资源文件。Hermes 的[技能工具组](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tools/toolsets.py#L108-L116)包含列举、查看和管理技能的工具。管理操作可创建新技能，也可原地修改已有技能，包括来自外部目录的已有条目。[Curator](https://hermesagent.com/docs/user-guide/features/curator)记录使用、查看和修订活动，并维护活跃、陈旧和归档等状态。

## 委派、定时任务与用量

[子任务委派](https://hermesagent.com/docs/user-guide/features/delegation)会创建具有独立上下文的子实例，子实例可以继承工具访问范围，最终摘要返回父会话。[Kanban](https://hermesagent.com/docs/user-guide/features/kanban)在持久化看板上记录工作项与交接，工作进程以各自身份开展活动。[Cron](https://hermesagent.com/docs/user-guide/features/cron)则保存计划、触发时间与执行配置，其中存在无需调用模型的任务类型。

[`IterationBudget`](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/agent/iteration_budget.py#L26-L57)在进程中记录迭代上限和已使用次数。一次成功的 `consume` 增加计数，`refund` 可归还一次计数，读取剩余次数也经过同一把锁。[对应测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/agent/test_iteration_budget_race.py#L53-L74)构造了额度用尽、拒绝下一次调用、归还一次后恢复可用的过程。

运行结果还包含另一组计量信息。[API 结果测试](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/tests/gateway/test_api_server_runs.py#L553-L604)检查实际服务本轮请求的模型、提供方、输入与输出 token 和缓存读写量。迭代计数以轮次为单位，模型用量以 token 等单位记录。一轮工作的货币成本还取决于具体服务方和计费约定。

[Hermes 许可文件](https://github.com/NousResearch/hermes-agent/blob/v1.0.2/LICENSE)列明源码使用 MIT 许可，并专门说明第三方注册客户端凭据的使用范围。[MCP Python SDK 的版本许可](https://github.com/modelcontextprotocol/python-sdk/blob/v2.3.0/LICENSE)为 MIT。
