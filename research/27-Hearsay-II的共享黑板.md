# Hearsay-II 的共享黑板

资料整理于 2026 年 12 月 12 日。

一位使用者在查询人工智能文献摘要时，问了句「Are any by Feigenbaum and Feldman?」，意思是先前列出的文献里，有没有费根鲍姆和费尔德曼合著的作品。录音长 2.25 秒。第一批写上黑板的 90 个词假说里，只有 4 个对应实际说出的词。漏掉的一个是极短的 ANY，另一个是作者的姓 FEIGENBAUM。后来，系统从句子两端各找回一个词。两段独立形成的短语最终借助同一条 ANY 记录接在了一起。[原文第 222–225 页，图 5](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=10) · [第 227 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=15) · [第 231 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=19)

这段识别经过出自 Lee D. Erman、Frederick Hayes-Roth、Victor R. Lesser 和 D. Raj Reddy 于 1980 年发表的[《The Hearsay-II Speech-Understanding System: Integrating Knowledge to Resolve Uncertainty》](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=1)。Hearsay-II 是美国国防高级研究计划局资助的五年语音理解研究计划中的一个系统。论文展示了 1976 年 9 月的程序配置，参与协作的是从事声学分析、词语识别、语法分析和搜索控制等工作的专用程序。作者把这些独立程序称为知识源（knowledge source，KS）。[原文第 218–219 页，图 2、图 3](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=6)

## 黑板里一条记录的含义

黑板是各知识源共用的数据库。最下层存放从声音信号中提取的参数，往上依次有声学片段、音节、词、词序列、短语和数据库接口。每个假说占据其中一层，带有该层的标签、在录音中的起止位置和可信度评分。新假说与促成它的已有假说之间还会建立链接。同一段录音可以同时有几种相互冲突的解释。一个词也可能同时为几个短语提供证据。[原文第 218–221 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=6) · [第 229 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=17)

论文图 5 沿水平方向画出录音时间，每一格时间单位为百分之一秒。方框的位置表示假说所指的那一段声音，框内另有数字说明它在第几步产生。两种时间在这里各有含义。关于录音开头的词，可能直到识别过程后半段才出现。可信度采用作者自定的 0 至 100 分量表。图里的正确词界由人听辨，星号也由作者用来标示正确项。论文的 39 步叙述省略了条件检查、例行评分和从未获选的动作，有些连续执行的预测与核验也合写为一步。[原文第 223–225 页，注 5 与图 5](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=11) · [第 228 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=16)

## 一条音节假说引出的两项工作

在这套程序中，每个知识源都可以新建或修改黑板上的假说。知识源的条件程序事先登记自己关心的变化类型。黑板监视器发现对应的变化，就把检查条件这件事放入调度队列。条件程序执行时会得到指向这些变化的指针，还能检索黑板上已经存在的假说，检查它们能否组成某种特定关系。[原文第 218 页，注 3](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=6) · [第 222 页，图 4](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=10)

例如，POM 从声学片段中辨认出一个可能的音节类别，将它写到音节层。这次写入同时引起两个知识源的关注。MOW 寻找发音中含有这种音节的词，RPOL 负责给新建或发生变化的假说评分。RPOL 关心各层的变化，在论文所述的运行中，它以很高的优先级紧跟写入动作执行。[原文第 220 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=8) · [第 223 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=11)

条件成立后，队列里可以再增加一个具体动作。它附带两份说明。一份称为刺激框架，列出哪些现有假说满足了条件。另一份称为响应框架，描述动作可能给黑板带来的变化。对 MOW 而言，前者包含刚出现的那条音节记录，后者预告可能在覆盖这个音节的时段内产生词假说。此时具体的词还有待查找。

每一轮，调度器都为排队的条件检查和动作重新计算优先级，取出最高的一项执行。监视器还会随黑板变化更新一份全局记录。调度器从中取得各层各时段内当前最佳假说的评分、覆盖时长，以及这些假说出现后又做了多少处理。一个高分片段如果迟迟拼不进更大的结构，调度器对继续处理它的价值也会重新估计。[原文第 221–222 页，图 4](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=9)

## 留在程序内部的词

POM 先定位音节核，再向两侧分析。一个核的位置通常会出现三至八个音节类别假说。MOW 使用一部按音节类别反查词语的发音词典，在 1,011 个词里，每处音节核通常能找到约 50 个候选词。WIZARD 再沿每个词的发音网络寻找与声学片段最吻合的路径，给出评分，调整词的起止位置。[原文第 226 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=14)

这些计算结果有一部分暂时留在 MOW 的内部存储里。第 2 步，负责控制搜索范围的 WORD-CTL 已在词层写下一类特殊的「目标假说」，其中记着各段录音里打算产生多少词假说。MOW 据此结合时间和评分选出一批词，写上黑板。搜索停滞时，WORD-CTL 可以改动目标，再次触发 MOW。作者在文末还记载了另一种内部存储，词序列程序用大型位矩阵保存词与词的相邻关系。[原文第 226–227 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=14) · [第 246 页，第 4.3 节](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=34)

这一次，最初写出的词中，正确的四个是 ARE、BY、AND、FELDMAN。系统另外写下句首和句尾两个边界标记。第 6 步，WORD-SEQ 根据语法允许的相邻词对和声音衔接情况等信息，形成四个可继续扩展的片段。它们分别是带句首标记的 ARE、带句尾标记的 AND FELDMAN，以及 EIGHT 和 SHAW AND MARVIN。后两个也通过了 PARSE 的语法检查。它们都能出现在这个查询语言的合法句子中。[原文第 227–229 页，步骤 6–10](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=15)

## ANY 在句首出现，又在句尾的搜索中被找到

PARSE 给四个片段各建了一条短语记录，关联支持它的词序列和语法分析结果。这产生了四项预测工作。排在队列里的 SHAW AND MARVIN 最终没有获得一次预测机会。句子两端先有了进展，调度器一直在选择其他动作。[原文第 228–229 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=16)

第 11 步，PREDICT 把语法上允许接在 ARE 后面的 292 个词列入这条短语的预测属性。读到这一属性的 VERIFY 先查黑板上有没有时间相邻的对应词，再查 MOW 内部留存的候选，最后还可以请 WIZARD 直接用发音网络匹配声学片段。核验通过的词会记在短语的核验属性中，黑板上缺少的词记录也在此时补建。论文列出了核验结果，没有逐词注明究竟在哪一次查找中命中。[原文第 229–230 页，步骤 11](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=17)

292 个词中有 15 个通过核验。REDDY 得 85 分，占据录音的 0.26 至 0.52 秒。ANY 得 65 分，占据 0.24 至 0.49 秒。CONCAT 分别将它们接到 ARE 后面，生成两个短语。接下来调度器把工作转到了句尾。从 AND FELDMAN 往前预测的 100 个词中有 24 个通过核验，FEIGENBAUM 得 80 分，覆盖 0.72 至 1.50 秒。作者在注 10 里专门提到，这个姓氏覆盖的时间很长，时长在调度器估算后续工作价值时起了作用。[原文第 230 页，步骤 11–16 与注 10](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=18)

继续从姓氏往前找，VERIFY 在黑板上找到了 BY 和 ABOUT。两者都形成了短语。第 23 步，从 BY 开头的那条短语再往前预测，VERIFY 找到的 ANY 正是第 11 步留下的记录，时段和评分都没变。第 25 步，CONCAT 将 ANY 接到 BY 前面，又发现它已经是另一条短语 ARE ANY 的末词。经过整句语法检查，CONCAT 一次合并了首尾两段，写出覆盖 0 至 2.25 秒、评分 85 的完整句子。[原文第 230–231 页，步骤 17–25](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=18)

## 完整句子出现后的搜索

短语在扩展过程中可能被标为「拒绝」。例如，某一侧的预测词全部未通过核验，原来的短语便可能失去继续扩展的资格。如果一个词序列支持的短语全部遭到拒绝，这一标记还会传回词序列，重新触发 WORD-SEQ。它可以缩短已有序列，或重新生成先前因评分低而没有写上黑板的词序列。[原文第 228–229 页](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=16)

第 26 步，STOP 将几十个竞争假说置为非活动状态。它逐一查看尚未完成的短语，利用这些短语尚未覆盖的时段内已有的词评分，估算补全后还有没有可能超过目前最好的整句。论文把这次操作记作停用，没有说明相关记录是否从存储中物理删除。[原文第 231–232 页，步骤 26](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=19)

另一些假说仍在继续发展。第 27 步，早先的 ARE REDDY 再次获得处理，后来还接上了 CITED 和 BY。第 33 步出现了另一条 ANY，评分 30，时间为 1.05 至 1.26 秒。尽管拼写相同，它指向录音里另一处声音，与先前连接首尾两段的 ANY 各有自己的记录。[原文第 232 页，步骤 27–37](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=20)

第 38 步，可继续扩展的竞争项已被排除，STOP 接受了第 25 步生成的句子。第 39 步，SEMANT 从语法树中提取查询含义，生成一条按作者筛选先前文献列表的请求，作者字段里并列放着两个姓氏。使用者话里省去的「先前那份列表」属于对话的上下文。负责应答的 DISCO 用有限状态模型保存持续中的对话状态，接收 SEMANT 的解释，组织向使用者显示的结果。[原文第 232–233 页，步骤 38–39](https://mas.cs.umass.edu/Documents/Erman_Hearsay80.pdf#page=20)
