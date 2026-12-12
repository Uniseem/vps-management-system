# Open-RMF 中的任务竞标与改派

资料整理于 2026 年 12 月 12 日。

## 一份回标里的四台机器人

2024 年 1 月 27 日，Open-RMF 社区成员 cwrx777 公布了一段巡检任务的运行日志。当时他在模拟电梯离线，关闭了与电梯相关的通道。日志里从排队到开始处理，反复出现同一个任务编号 `patrol.dispatch-0`。[Open Robotics 社区讨论 #414，第 10 帖](https://discourse.openrobotics.org/t/how-to-inform-rmf-that-lift-or-door-are-not-available-414/44744)

调度器先将这项任务加入竞标队列，随后宣布竞标开始。名叫 DeliveryRobot 的车队适配器收到公告，接着打印出本次规划涉及的数量，4 台机器人、1 份请求。它提交的方案里只出现了一台机器人的名字 DeliveryRobot_02，加入请求以后的计划成本为 196.601681。调度器记下收到 1 份回应，宣布 DeliveryRobot 车队中标，并把 DeliveryRobot_02 列为预计执行者。

车队适配器随后报告已收到授标，开始为 DeliveryRobot_02 处理这项任务。紧接着的记录是适配器进程退出，退出码为 −11。公开片段只展示了一份回应，看不出还有哪些车队听到了公告，也没有随后发往调度器的确认消息、机器人走过的路线或改派记录。2 月 27 日，维护者 mxgrey 补充说，他在类似条件下重现了相近的调用栈，未能重现报告里的确切调用栈。[原始日志及后续讨论，第 10–15 帖](https://discourse.openrobotics.org/t/how-to-inform-rmf-that-lift-or-door-are-not-available-414/44744)

以下程序细节取自 Open-RMF 公开仓库 [rmf_ros2 的 2.15.1 版本](https://github.com/open-rmf/rmf_ros2/tree/2.15.1)。这一版本中，调度器、车队适配器和各台机器人的任务管理器分别保存着一次任务分派的不同信息。2024 年的帖子只记录了当时运行中可见的那几步。

## 公告从调度器抵达车队

调度器收到正式的分派请求时，会在活动分派记录中保存请求内容、任务编号和提交时间，在发给请求方的回信里标明任务正在排队。交给竞标程序的公告里有请求正文、任务编号、接收回应的时限以及是否只做试算的标记。任务在竞标队列里等到队首，竞标程序才记下开始时间，将公告发到 `rmf_task/bid_notice`。默认的两秒窗口从这次发布开始计算。[调度器参数](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L227-L238) · [请求回信](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L558-L575) · [分派记录](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L632-L648) · [竞标队列与计时](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/bidding/Auctioneer.cpp#L131-L167)

[Open-RMF 的任务分派说明](https://github.com/open-rmf/rmf_demos#task-dispatching-in-open-rmf)把公告的接收者称为各车队的适配器。每个参与竞标的适配器订阅同一公告话题，先读到任务编号，再将整份公告交给本车队处理。请求正文里可以指定一个车队名，或列出多个车队名。适配器发现自己不在名单中时便结束处理。请求格式有误、内容无法转换成车队认识的任务时，适配器可以返回只带错误信息的回应。回应沿 `rmf_task/bid_response` 发回，带着原公告的任务编号。[话题名称](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/include/rmf_task_ros2/StandardNames.hpp#L22-L32) · [公告订阅与回应](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/bidding/AsyncBidder.cpp#L48-L84) · [车队名与请求检查](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L501-L569)

## 车队内部算出一组队列

车队适配器先收集仍接受分派的机器人各自预计可以接手下一项工作的状态。空闲机器人的起点是此刻的状态。正在工作的机器人有一份预计结束状态，任务管理器用当前时间和剩余时长更新其中的时间。如果机器人还有直接指定给它的任务，管理器会取这串任务最后一项的预计结束状态，并计入当前任务已经积累的延误。[每台机器人的预计结束状态](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L871-L910)

接着，适配器从这些机器人的分派队列中取出尚在等候的请求，跳过自动生成的任务，再加入车队里暂时没有归属的请求和刚收到的新请求。规划器一次取得这批请求和各台机器人的预计状态，返回按机器人划分的任务序列。由此，一次新竞标的计算范围也包括先前已经分给机器人的待办任务。[汇集车队状态](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L1921-L1947) · [提取待办请求](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L1033-L1051) · [加入新请求并规划](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L327-L359)

适配器在整组序列里查找新任务的编号。找到它的那条队列给出了预计执行者，该项任务的结束状态给出了预计完成时间。车队回标时把这两个值同车队名、当前分派成本和新方案成本一起发出去。完整的任务序列另存于车队内部，以新任务编号为索引。只做试算时，适配器发出回应便结束处理，省去保存步骤。[回标内容与暂存方案](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L589-L679)

## 授标命令里的车队名

竞标程序收集与队首任务编号相符的回应。窗口结束时，它汇集各份回应中的错误，再从含有方案的回应中选择。这个版本的调度器初始化时采用预计完成时间最早的方案。没有任何方案获选时，调度器把分派状态记为 `FailedToAssign`，发布失败的任务状态，并允许下一轮竞标开始。[竞标回应的归集](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/bidding/Auctioneer.cpp#L104-L128) · [默认评选程序](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L318-L327) · [预计完成时间的计算](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/bidding/Auctioneer.cpp#L310-L360) · [未能分派的记录](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L790-L837)

一旦选定方案，调度器就在自己的记录里写下车队和预计执行者，并将状态改为 `Selected`。发往 `rmf_task/dispatch_request` 的授标命令带有车队名、任务编号、命令编号、时间戳和命令类型。预计执行者的名字留在调度器的记录里。收到命令的其他车队据此清除自己为这项任务暂存的方案。中标车队用任务编号取回整组序列，取出后立即删除暂存条目。[授标记录与命令字段](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L840-L864) · [车队处理授标](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L688-L764)

## 授标抵达时，队列可能已经变了

车队会检查暂存方案里的任务有没有在等待期间开始执行，以及分到工作的机器人是否仍在车队、仍然接受分派。每台机器人的管理器有一份最多容纳 100 个任务编号的登记表，任务开始时就会写入。检查方案时，车队合并这些表中的编号。只要某个待分派项已经出现在登记表里，整组方案就失去了时效。[开始执行时的登记](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L1760-L1768) · [登记表的保留范围](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L2205-L2219) · [方案有效性检查](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L959-L1015)

这时，适配器从旧方案中找回本次获授的请求，把它放入待分配集合，再汇集车队此刻的状态和队列。重新计算开始时，适配器还记下最近获授的任务编号。结果返回时，若该编号已变化，或新序列又未通过有效性检查，适配器会再次计算。有效结果送到各机器人的任务管理器后，适配器清空待分配集合，更新车队成本。[从旧方案取回请求](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L764-L806) · [重算期间的新任务与队列更新](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L1018-L1096)

另有一种改派从单台机器人的任务管理器发起。它取出分派队列中等待执行的非自动任务，把请求交回所属车队。候选者仍在原车队范围内，原机器人若仍接受分派，也有可能再次取得这些任务。若这次改派失败，管理器会发布这些待办任务的取消状态，把编号也写进前述登记表。因此，登记表里还会出现尚未开始就已取消的任务。[机器人改派接口](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/include/rmf_fleet_adapter/agv/RobotUpdateHandle.hpp#L493-L500) · [从分派队列取出的范围](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L2500-L2516) · [改派失败后的记录](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L1052-L1149)

## 调度器和机器人各自留下的记录

车队适配器用命令编号回送确认。等待确认期间，调度器每秒检查一次尚未确认的命令，重发仍在时限内的命令。超过十秒的授标命令会被移出等待集合，下一轮竞标得以继续。若同一授标再次抵达车队，而暂存方案已经取走，适配器会从各机器人的当前任务和队列中查找该任务编号，找到便再次确认。[重发定时器](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L291-L305) · [超时处理](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L957-L1008) · [重复授标的查找过程](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/agv/FleetUpdateHandle.cpp#L703-L750)

在这个版本的调度器中，确认处理函数按命令编号找到原命令。当分派仍处于 `Selected` 时，函数将其改记为 `Dispatched`，移入已结束的分派记录。这个分支没有读取确认消息里的成功标记。已结束的分派记录默认保留 100 条，达到上限后先移去提交时间最早的一条。[确认处理函数](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L1010-L1060) · [历史分派记录](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L913-L936) · [默认容量](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_task_ros2/src/rmf_task_ros2/Dispatcher.cpp#L234-L238)

机器人实际执行到哪一步，记录在任务管理器发布的另一组消息里。排队时，消息中已有分配对象、计划开始时间和预计结束时间。执行期间，管理器写入已完成阶段的快照和起止时间、当前阶段的编号、待执行阶段列表及剩余时间估计。发生中断时，仍在生效和已经解除的中断都以各自的标记保存在任务状态里。各阶段的日志带有同一个任务编号，随单独的日志消息发出。[排队任务的状态](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L2384-L2435) · [执行中的阶段与日志](https://github.com/open-rmf/rmf_ros2/blob/2.15.1/rmf_fleet_adapter/src/rmf_fleet_adapter/TaskManager.cpp#L456-L570)
