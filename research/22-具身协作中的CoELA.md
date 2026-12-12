# 具身协作中的 CoELA

资料整理于 2026 年 12 月 12 日。

Bob 打算去厨房，让 Alice 搜查其他房间。Alice 收到消息时已经在厨房里，Bob 还不知道她的位置。她提出自己留下搜查厨房，Bob 接受了新的分工，改变原定路线。这一小段对话出自 Hongxin Zhang、Weihua Du 等人在 ICLR 2024 发表的[《Building Cooperative Embodied Agents Modularly with Large Language Models》图 3a 与附录 C.4](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=24)。

论文中的 CoELA 全称为 Cooperative Embodied Language Agent。Alice 与 Bob 是模拟住宅中两个可以移动、抓取物品、观察同伴和发送消息的角色。两者接到同一个任务目标，各自决定下一步行动。厨房里发生的这次分工，始于一方在消息里说出了另一方看不见的现场情况。

## 同一套住宅中的两份视野

在 [ThreeDWorld 多智能体搬运任务 TDW-MAT](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=20) 中，住宅里分布着十件目标物品和两到五个容器。两名成员在三千帧内把物品送到卧室的床边。每人有两只手，一个容器最多装三件目标物品。一名成员发现东西时，自己能否拿走它，还取决于手里有没有空位、容器里已经装了什么，以及是否知道目的地在哪儿。

每名成员从自己的相机取得一幅 512 × 512 的彩色图像和对应的深度图。感知模块在图像中识别物体实例，再根据深度和自身位置推算物体的空间坐标。系统把三维信息沿高度方向汇总为[俯视语义地图，附录 A.1、图 6](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=16)。一个格子对应地面上 12.5 厘米见方的区域，图层记录物体类别、空间占用和已探索区域。随着角色转身或走入另一个房间，新观测逐步补充这份地图。

在公开实现中，模拟器根据当前视野内的角色标识确定同伴持物信息是否可见。看到同伴时，观察者可以取得对方两手里的物品和容器内容。看不见时，这两个位置返回空值。观察者还保存最近一次辨认出的同伴房间。某人上次在哪儿、此刻是否看得见他、现在掌握多少持物信息，因而分别来自不同的记录。[环境观测的生成](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/tdw_gym.py#L461-L489)、[持物信息的填写](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/tdw_gym.py#L545-L585)和[最近位置的更新](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/lm_agent.py#L197-L205)分别展示了这些记录的来源。

## 个人记忆中的场景、经历和动作

[论文附录 A.2](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=17)把记忆分成三部分。语义记忆保存场景地图、任务进度、自身状态和已经观察到的同伴状态。论文描述的进度记录从零开始，在成员接近交付位置时更新。离开一个房间后，另一名成员仍可移动其中的物体，先前留下的位置记录因而可能过时。

情景记忆保存执行过的高层行动和实际对话。自己说过的话、对方发来的新消息都进入对话历史。程序性记忆包括把高层计划展开成具体动作的程序，以及语言模型和视觉模型的参数。作者将模型微调列为这部分知识发生改变的情形。一次搬运过程中积累的房间见闻和聊天内容保存在前两类记忆中。

[公开代码的搬运任务规划入口](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/LLM/LLM.py#L478-L517)从当前记录生成一段第一人称描述，包含已用帧数、手中物品、房间探索进度和队友信息。程序从行动历史末尾取最多十条，从对话历史末尾取最多三条，填进当次模型输入。较早的一句话可能已离开这段文字，它所涉及的物品仍可能留在地图上。

## 一条消息从拟稿到送达

[论文第 4 节](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=5)把拟写消息和选择行动分成两次处理。通信模块先根据目标、状态、最近行动和对话生成一句可能要说的话。规划模块把发送这句话列入可选行动，同时列出当前可以去的房间、可以拿起的物品、装入容器或运送物品等选项。只有选中发送，文字才进入环境的通信通道。

[图 7 的单步记录](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=19)停在第 135 帧。Bob 手里有面包和橙子，在编号 4000 的客厅又发现两个苹果。他上次看见 Alice 的地点是办公室。通信模块拟出一段话，报告自己手上的食物和苹果的位置，并询问 Alice 能否搜索办公室和厨房。规划模块最终选了继续探索当前客厅。执行模块给出的下一项动作是向前移动半米。Alice 在这一步没有收到那段关于苹果的消息。

在[搬运环境的消息处理过程](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/tdw_gym.py#L694-L740)中，发送动作将文本放进发信者对应的位置，环境按每帧五百个字符计算消息占用的时间。环境随后把这一轮的消息复制到两个角色的观测里，并清空临时记录。各自的[接收逻辑](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/lm_agent.py#L446-L449)给非空文本加上发信者名字，追加到个人对话历史。双方因此都能读到同一次发言，各自的地图和行动记录仍由各自维护。

公开实现还记录了上一次高层计划是否为发信。若刚刚发过消息，[下一轮规划会跳过拟稿](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/LLM/LLM.py#L492-L517)。一项移动或抓取计划可以持续多个底层动作，期间新收到的消息先进入历史。负责选择高层行动的函数在[当前计划为空时再次被调用](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/lm_agent.py#L568-L602)。

## 双智能体搬运中的一次分工

[附录 E 表 6，第 27 至 28 页](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=27)保留了 Alice 在一次搬运任务中的目标、历史、候选动作和最后选择。任务包含三支笔、一个打火机、三台 iPod、两个钱包和一把钥匙。

**对话中约定的路线。** Alice 提出由 Bob 把装有钥匙和钱包的篮子送往编号 2000 的卧室。她打算去编号 6000 的客厅拿笔，再去编号 1000 的客厅拿容器。Bob 回信说自己正前往卧室。后来他又发来一条消息，报告钥匙和钱包已经送到。

**Alice 的行动记录。** 她在第 584 步发过消息，第 585 步开始去取一个塑料篮。接下来的记录里，她依次拿起一台 iPod、一个钱包和一支笔，分别在第 889、1033 和 1098 步选择装篮。第 1131 步，她开始把手中的物品运到床边。记录里的塑料篮和笔各有自己的编号。

**下一次选择。** 到第 1313 步，Alice 在卧室里，双手空着。进度描述列出了五件物品。办公室里的两台 iPod、编号 1000 客厅里的柳条篮和编号 6000 客厅里的另一支笔仍在她的记录中。新拟的消息包含自己的交付进度、办公室里的发现，以及请 Bob 负责那两台 iPod 的提议。最终选中的行动是去拿编号 1440084 的笔。这一轮的记录到选定行动为止，没有后续消息表明 Bob 接下了办公室的工作。

## 同伴已经拿起的物品

[附录 C.4 对图 3d 的说明](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=23)记录了另一次求助。Bob 在客厅里发现目标物品时，自己的容器已经装满。他把发现地点和求助请求告诉 Alice。Alice 随后来到那里，拿起物品。这里接收方的回应出现在移动和抓取记录中。

公开版本的搬运智能体会把[同伴手中及其容器里的物品编号](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/lm_agent.py#L479-L505)加入本地的 `satisfied` 列表，清除地图上对应的旧位置。[生成待取物品清单](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/lm_agent.py#L156-L169)时会跳过这些编号。[进度文字生成函数](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/LLM/LLM.py#L340-L354)也会把列表中的目标物品写入已运送的描述。

模拟器另有一份[任务完成记录](https://github.com/UMass-Embodied-AGI/CoELA/blob/3e12dea925d735eefce33da71806ae9da6fcaf3f/tdw_mat/tdw-gym/tdw_gym.py#L419-L431)。它检查目标物品是否位于卧室、与床的水平距离是否小于三米，并保留此前已经满足条件的编号。因此，某件物品可能已从 Alice 的待取清单消失，Bob 还在拿着它走向卧室。

论文[图 5a](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=9)记录了另一个细节。Alice 看见 Bob 一手拿着容器，一手拿着汉堡，发消息提醒他把汉堡装进去。此时 Bob 已经在做装入动作。Alice 看到的持物状态没有显示这项正在进行的操作。

## 人类参与的家务实验

论文另有一组 [C-WAH 人机实验，第 5.3.2 节](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=7)。这里的 Alice 由真人操作。八名参与者每人完成十轮，合计八十轮，分布在含独自完成任务在内的四种实验条件中。参与者可以点击可见物体选择动作，通过聊天框与同伴沟通。家务任务用物品、放置位置和数量描述。[附录 B.2](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=21)记载，这个环境里的发信占用一个时间步，每次最多五百个字符。

[图 10](https://proceedings.iclr.cc/paper_files/paper/2024/file/54b8b4e0b4ba4aad112e84f32e3b5dbb-Paper-Conference.pdf#page=24)中，人类参与者先说自己在卧室找到了纸杯蛋糕和果汁，其他房间可以由同伴搜索。CoELA 回答自己已在厨房，接下来会在柜子和电器里寻找酒、苹果和磅蛋糕，同时询问那两件物品放上厨房餐桌后的进度。参与者随后确认已经放好，接下来打算搜索客厅和浴室。三次发言依次留下了发现物品、分开搜索、放置完成与下一段行程的信息。

文中源码细节来自作者团队的[公开仓库，提交 3e12dea](https://github.com/UMass-Embodied-AGI/CoELA/tree/3e12dea925d735eefce33da71806ae9da6fcaf3f)。对话与动作片段来自正式论文的图示和附录记录。
