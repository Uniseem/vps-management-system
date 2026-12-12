# Letta 中的共享记忆块与后台整理

2026 年 12 月 12 日整理。

在 Letta 的一个官方例子里，主管和执行者各自有一段文字说明自己的身份。两人还能读到公司制度。主管与执行者的身份说明都叫 `persona`，内容各不相同。公司制度只存了一份，两人都引用了它。这个例子里没有出现主管向执行者转发制度的消息。[Letta V1 的共享记忆示例](https://docs.letta.com/v1-sdk/memory/shared-memory)

## 一、主管写下的任务怎样进入执行者的视野

例子中，公司制度所在的记忆块叫 `organization`。块有自己的数据库标识，另有供模型辨认的标签、一段用途说明、正文和字符数上限。服务端把一个智能体所关联的块编入系统提示，模型接到请求时，眼前已经有这些文字。两个角色之所以读到同一份制度，是因为它们关联了同一个块标识。两段身份说明即使标签相同，仍可以各自保存。[记忆块的构成](https://docs.letta.com/v1-sdk/memory/memory-blocks)与[Letta 对上下文生成过程的说明](https://www.letta.com/blog/memory-blocks/)

在这份文档另举的任务分配例子中，主管与全体执行者共同关联一块名为 `task_queue` 的文字。主管把任务写进去，执行者读出任务，再把办理状态写回原处。一个人改变任务状态之后，主管和同样关联了这块文字的其他执行者都能看到变化。文档说明了任务和进度由谁填写，没有描述多人同时看到同一项任务时，哪一位会取得独占的处理权。

还有一次交接只涉及两名成员。交出任务的一方先把背景写进 `handoff_context`，接手的一方开始工作时读取它。这两个例子中的读者范围都由块与成员之间的关联决定。交接记录里能看到哪些来龙去脉，取决于交出任务的一方实际留下了什么。把这块文字交给另一人，并没有同时把原会话的逐条发言也交出去。[V1 文档中的任务、交接与共享知识示例](https://docs.letta.com/v1-sdk/memory/shared-memory#common-patterns)

### 同一块文字有多少人能改

V1 文档把只读属性放在块上。某块被标为只读后，关联它的智能体仍能读到正文，记忆工具会拒绝修改。官方举过全局配置的例子，更新来自外部应用，智能体读取更新后的值。这个属性对整块生效，没有为每个关联者分别设置读写身份。

可写块上还会发生内容覆盖。两名成员都读过一份旧稿，随后各自提交全文改写，最终留下的是后写入的版本。局部替换则依赖原片段仍在正文中，另一人先改掉这段文字，原先的替换就可能找不到目标。文档把追加、局部替换和整块改写分开描述。[只读属性](https://docs.letta.com/v1-sdk/memory/shared-memory#read-only-blocks)与[并发编辑](https://docs.letta.com/v1-sdk/memory/shared-memory#concurrency)

## 二、一条署名消息的往返

Letta 在 [0.7.0 发布版](https://github.com/letta-ai/letta/releases/tag/0.7.0)中还保留了成员直接联系彼此的工具。创建智能体时，多智能体通信工具有单独的配置项。共享了某段记忆的两人是否还会直接交谈，取决于各自拥有的工具和后来实际发起的调用。[工具分配逻辑](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/services/agent_manager.py)

在等待答复的那条路径上，发送方指明同一组织中的收件人。系统把发件者的标识和回信方式添在正文前面，以发件者的名字送入对方的会话，消息角色记为系统。对方接下来可能经历多步处理。发送端收集其中经由 `send_message` 表达出来的答复，按顺序拼接，再附上答复者的标识。没有采集到这类发言时，返回值会写明对方未答复。[定向发信](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/functions/function_sets/multi_agent.py)与[答复提取过程](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/functions/helpers.py)

异步发信时，调用方很快得到一条发送确认。收件人若想把结果带回去，来信中的说明指向一次新的异步发信。最初的确认只反映了发信一侧的进展。收件人何时办理、是否另行回信，是随后发生的事。

同一版还有按标签寻找一组收件人的工具。发件者可以指明全都要具备的标签，以及其中至少要具备一项的标签。系统找到人选后分别发出消息，按处理完成的顺序收集结果。每份结果带着成员标识，成功执行但没有对外发言的成员会留下无答复标记。该工具返回给发起者的是一组分别署名的答复，代码中没有把每个人的答复再逐一传给其他收件人的步骤。[0.7.0 的异步发信与按标签发送](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/functions/function_sets/multi_agent.py)

## 三、谁在谈话结束后接手整理

2025 年 4 月 21 日，Letta 在 [Sleep-time Compute 发布说明](https://www.letta.com/blog/sleep-time-compute/)中描述了一对长期配合的智能体。前台成员与用户交谈，能够查询过去的对话和已归档的资料。后台成员承担核心记忆的编辑工作。用户一直在与前台成员说话，决定哪些细节留在以后对话中的却还包括另一个成员。

### 组建时已经分好的工作

在 0.7.0 的创建流程中，服务器取出前台成员当时已经关联的全部记忆块标识，把它们也交给新建的后台成员。后台成员另有一块 `memory_persona`，记录其整理会话记忆的职责。这块身份说明在创建后台成员时单独生成。服务器随后建立一个组，把前台成员登记为管理者，把后台成员列入参与者名单。[服务器创建这对成员的过程](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/server/server.py)

两人的分工还写在基础工具清单里。前台得到发言、搜索对话、搜索归档的工具。后台得到局部替换、插入、重新撰写整块内容和结束编辑的工具。于是，前台能读到的某段文字可以由后台维护，块本身仍然可写。组内这项分工来自两个成员各自拿到的工具。[0.7.0 的工具清单](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/constants.py)

### 第一次整理发生在哪一轮

服务器自动建立这对成员时把频率设为 5。新组的计数器从 −1 起步，前台完成一次外层调用之后，计数加一，再取除以 5 的余数。余数为零时，组内调度程序向参与者分派整理工作。因此，沿这段逻辑连续执行，触发点落在第 1、6、11 次调用。一次外层调用内部可能连续调用模型和工具好几次，计数器在这一整段结束后才前进一次。[建组与计数逻辑](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/services/group_manager.py)、[后台任务的触发位置](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/groups/sleeptime_multi_agent.py)与[前台的多步处理](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/agent.py)

每逢触发，调度程序读出上一次记录的消息位置，同时把本轮最后一条消息的标识写进去。后台成员据此前的位置查找间隔中的消息，再接上本轮记录。这个位置在派出工作时就已经前移。后台任务另有运行记录，完成或失败的状态稍后写入。仅凭组内保存的位置，还无法知道那段对话是否已经整理完毕。[消息位置与任务状态](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/groups/sleeptime_multi_agent.py)

### 后台收到的谈话经过一次转写

转写函数取出普通用户发言的正文。碰到助手发言时，它查看第一项工具调用。对外发言会留下说出的内容，其他工具调用会留下工具名。含有有效返回正文的工具结果也可能进入记录。系统消息被略去。前面那种来自同事的署名来信，在以系统消息身份经过这个函数时，原文便不会进入这份转写稿。[组内消息转写函数](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/groups/helpers.py)

调度程序把这些文字用换行连接起来，作为一条角色标为用户的消息交给后台成员。后台成员接到的这一条消息里，可能同时出现用户说的话、前台对用户的答复，以及工具带回的材料。它还读得到与前台共同关联的记忆块。哪些新情况会进入长期保留的正文，取决于此后实际执行的编辑。[后台成员接收转写稿的过程](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/groups/sleeptime_multi_agent.py)

前台再次处理输入时，内部步骤会按块标识从数据库取值，检查内容变化，再组装发送给模型的消息。系统提示的重建函数会核对其中已有的记忆文本。一次已经发给模型的请求仍然带着当时的内容。后台改动写入、前台重新读取、模型在下一份输入中见到文字，分别发生在这条路径上的不同位置。[记忆读取](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/agent.py)与[系统提示重建](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/services/agent_manager.py)

## 四、读完一份资料后离开的成员

0.7.0 的服务器还为文档整理单独创建临时成员。它先在前台成员的记忆里寻找以资料来源命名的块。没有找到时，就新建一块空白文字并关联到前台。服务器把这一块的标识交给临时成员，另给它一段自己的身份说明，并把资料来源的描述放进专门的指令块。

随后，服务器逐段取出原文，每一段都作为一条用户消息送给临时成员。临时成员在阅读过程中就能改写与前台共享的那块文字。官方用“随时可读”形容这种过程，前台在整份文档处理结束之前就可能读到中途积累的内容。正常遍历完资料后，服务器删除临时成员。那块按资料来源命名的文字仍与前台关联。[文档处理的公开说明](https://www.letta.com/blog/sleep-time-compute/)与[临时成员的创建、逐段阅读和删除](https://raw.githubusercontent.com/letta-ai/letta/0.7.0/letta/server/server.py)

## 五、研究论文中的一次提前阅读

Kevin Lin 等人于 2025 年 4 月发表的[《Sleep-time Compute: Beyond Inference Scaling at Test-time》预印本 v1](https://arxiv.org/html/2504.13171v1)研究了提前拿到背景材料、稍后才得知具体问题的过程。第 6 节和附录 D 留下了一个可以辨认原始材料的软件开发例子。

研究者把 ComfyUI 的两份改动提案分到同一组。智能体先拿到[第 5293 号提案](https://github.com/Comfy-Org/ComfyUI/pull/5293)的标题、说明和改动文件清单。这份提案涉及动态输入和输出。智能体可以据此浏览仓库、整理理解。正式任务随后才出现，内容来自[第 931 号提案](https://github.com/Comfy-Org/ComfyUI/pull/931)，涉及节点展开、循环与惰性求值等功能。这里的先后顺序由实验安排决定。

这一组研究共收集了 Aider 的 18 份提案和 ComfyUI 的 15 份提案。论文按既有文件的修改集合计算 F1 分数，新增文件不计入该项评分。这项记录能说明事先给出了什么背景、随后交付了什么任务，以及研究者如何计分。论文没有给出这两份提案在服务端双人组内流转的逐条消息记录。[论文附录 D](https://arxiv.org/html/2504.13171v1#A4)

## 六、Letta Code 中分头阅读历史的人

2026 年 2 月，Letta 公布了一个初始化记忆的实例。若历史来自以往的 Claude Code 和 Codex 会话，多个子智能体可以各自接手其中一段。每个成员在单独的 Git 工作树里整理自己读到的内容，各自的改动随后合并到主记忆。定期回顾近期会话的后台成员也有自己的工作树，整理结果带着提交说明合并回来。[Letta Code 的记忆仓库与子智能体](https://www.letta.com/blog/context-repositories/)

同年 3 月的[产品说明](https://www.letta.com/blog/our-next-phase/)提出逐步将服务端后台成员的工作移交给客户端子智能体。Letta Code 的[后台整理文档](https://docs.letta.com/configuration/memory)记录了两种触发时机，一种是完成指定数量的操作步骤，另一种是会话上下文被压缩时。开启复核功能后，拟写的记忆还会经过第二场后台会话，由智能体查看并修订。这个过程不会向用户发出审批请求。

这些整理结果可以留在一个智能体自己的记忆文件中。云端另有由组织持有、可关联到多名成员的共享仓库。成员的系统提示列出仓库位置和顶层文件，具体内容由成员打开文件阅读。一名成员提交并推送改动后，其他成员可以把这些提交同步到各自的本地副本。临时会话建立的关联随会话关闭而移除，持久关联一直保留到解除为止。[云端共享仓库的可见范围](https://docs.letta.com/concepts/shared-memory)与[会话及成员关联的存续时间](https://docs.letta.com/agent-sdk/repositories)
