# OpenAI 的学习与人类反馈

2026 年 12 月 12 日整理。各节日期按 OpenAI 研究页面的发布时间排列。有独立论文的研究另列论文题名和首次提交 arXiv 的日期。

## 一、人看过两段录像之后，机器拿到了什么

2017 年 6 月 13 日发布 [Learning from human preferences](https://openai.com/index/learning-from-human-preferences/)。这项研究由 OpenAI 和 DeepMind 合作开展。Paul F. Christiano、Jan Leike 等的论文 [Deep Reinforcement Learning from Human Preferences](https://arxiv.org/abs/1706.03741) 于 2017 年 6 月 12 日首次提交。

在赛车游戏 Enduro 的一项实验中，评价者关心车子能否与旁车保持并行。周围暂时没有其他车也可以。画面中的游戏分数和车速表都被遮住。交给评价者的每段录像只有 25 个时间步，约 1.7 秒。对这段驾驶的评价只涉及录像里发生的事，车子此前经历了什么已无从得知。[论文附录 A、B](https://arxiv.org/pdf/1706.03741#page=15)

评价者同时看到两段录像，可以选中其中一段，也可以表示两段同样好，或者无法判断。后两种答复在数据库里留下的记录不同。同样好会给两个选项各分配一半权重，无法判断则让这次提问退出训练样本。人并没有给每一帧画面单独打分。

奖励模型尝试解释整段录像得到的选择。它对连续画面作出估计，将一段录像内各时刻的奖励加在一起，用两段总和预测人会选哪段。这个过程中逐渐形成的即时分数，又成为驾驶行为的学习信号。研究者还让几份奖励模型分别预判人会选什么，优先把预测分歧大的录像组合交给人看。[论文第 2.2 节](https://arxiv.org/pdf/1706.03741#page=5)

研究团队报告，赛车学会了与车流保持并行。实验中能直接找到的人类判断是一段段的取舍，画面旁边显示的连续分数则来自模型对人类取舍的估计。Atari 实验里的奖励预测器循环读取最近 3,000 个标签，随着驾驶行为改变，新遇到的情况逐渐进入这批记录。[官方演示说明](https://openai.com/index/learning-from-human-preferences/)与[录像标签的保存方式](https://arxiv.org/pdf/1706.03741#page=15)

## 二、摘要为什么跳过了问候语

2019 年 9 月 19 日发布 [Fine-tuning GPT-2 from human preferences](https://openai.com/index/fine-tuning-gpt-2/)。Daniel M. Ziegler、Nisan Stiennon 等的论文 [Fine-Tuning Language Models from Human Preferences](https://arxiv.org/abs/1909.08593) 于 2019 年 9 月 18 日首次提交。

研究团队把同一段文字的四种续写摆在评价者面前，请对方选出最符合任务的一份。风格实验有时关心情绪是否积极，有时关心文字能不能让读者想象出具体景物。每项风格任务收集了 5,000 次四选一的反馈。选中一段续写，留下了它优先于另外三段的记录，余下三段之间的次序没有被问到。

在摘要实验里，研究者请评价者注意内容准确，整句沿用原文并不会直接受罚。接受约 6 万次人工反馈训练的模型常常把原文中的完整句子搬进摘要。研究者接着去找模型从什么地方开始摘录。原文开头有时是客套话，有时一开篇就是事情本身。[论文第 9 页的摘录分析](https://arxiv.org/pdf/1909.08593#page=9)

论文表 7 逐一核对摘要和原帖开头的三个词。在 30,000 篇 TL;DR 验证帖中，有 28.3% 的摘要沿用了原帖开头三个词。研究者又单列出 3,762 篇以问候语或特定开场词起头的帖子。在这个子集中，照搬开头三个词的比例为 0.2%。这些数字只记录起笔位置，跳过问候语后仍可能整句摘录后文。

作者讨论了一种解释，评价者很容易在原文中找到相同句子，由此快速确认摘要有出处。论文没有直接记录每位评价者核对文章的视线或决策过程。哪些文字被摘走可以从样本中复原，究竟是哪种考虑促成了那一次选择，仍有不确定性。[原论文表 7 及讨论](https://arxiv.org/pdf/1909.08593#page=11)

## 三、一次海边约会留下了哪些摘要细节

2020 年 9 月 4 日发布 [Learning to summarize with human feedback](https://openai.com/index/learning-to-summarize-with-human-feedback/)。Nisan Stiennon、Long Ouyang 等的论文 [Learning to summarize from human feedback](https://arxiv.org/abs/2009.01325) 于 2020 年 9 月 2 日首次提交。

一位发帖人说，明天要和刚认识不久的女孩骑车去海边，路上约半小时。他既紧张又兴奋，想知道带什么、到那里做什么。论文表 1 中，经人类反馈训练的模型在几句话里保留了第一次约会、骑车去海边、想请教的问题和情绪，省去了两人如何认识以及天气是否适合游泳。作者特意挑了一篇较短的帖子展示这一过程。[论文表 1](https://arxiv.org/pdf/2009.01325#page=5)

研究者为同一帖子收集不同来源的摘要，两两配对后分批送给标注员。每轮收回选择记录后，再用历轮积累的数据训练奖励模型。模型接收原帖与一份摘要，输出一个分数。两份摘要的分数差决定预测的偏好概率。公开的 TL;DR 数据包含 64,832 次摘要选择记录，同一篇原帖可能参与多次选择。[原论文第 3 节与图 2](https://arxiv.org/pdf/2009.01325#page=3)

评估中另有一项七级评分，分别询问重要信息是否齐全、摘要中的说法能否在原帖找到、脱离原文是否读得通，以及总体质量。研究者也亲自做过部分选择题，在这批题里，标注员与研究者的选择一致率为 77% ± 2%。这个数字描述两人是否选中了同一份摘要。[标注过程与分项评估](https://arxiv.org/pdf/2009.01325#page=5)

研究者还改变了训练中允许摘要模型偏离初始写法的程度。沿着奖励模型给出的方向继续优化，人给摘要的评价起初上升，随后又回落。奖励模型学到的评分关系来自有限的一批候选，训练后期出现的文字已经超出了当初频繁见到的写法。[发布页的过度优化实验](https://openai.com/index/learning-to-summarize-with-human-feedback/)

## 四、一次排序怎样成为多条偏好记录

2022 年 1 月 27 日发布 [Aligning language models to follow instructions](https://openai.com/index/instruction-following/)。Long Ouyang 等的 InstructGPT 论文 [Training language models to follow instructions with human feedback](https://arxiv.org/abs/2203.02155) 于 2022 年 3 月 4 日首次提交。

论文用一只聪明的青蛙说明标注员接到的工作。用户有时明说想读一篇青蛙故事，有时给出两篇例文，有时只留了一个开头。标注员要先揣摩对方想做什么，再写示范答案。意图实在含糊的输入会被跳过。约 40 名签约标注员参与数据制作，研究者通过书面说明、入组培训和共享聊天室答疑。[原论文第 3.2 至 3.4 节](https://arxiv.org/pdf/2203.02155#page=7)

训练材料按工作分成三批。示范答案对应约 1.3 万条训练提示，奖励模型使用的排序记录对应约 3.3 万条提示，另有约 3.1 万条提示供强化学习时生成回答。第三批提示本身没有配套的人工优劣标签，生成的回答由奖励模型打分。

在排序任务中，一位标注员一次看到四至九份回答。排完九份回答，可以从中读出 36 对先后关系。这 36 对都来自同一个人对同一道题的一次排序，每份回答反复出现在多对记录中。研究者发现，把这些关系拆散后混在一起训练，奖励模型只读一遍数据就出现过拟合。论文记载的训练过程把同一提示下的所有关系放回一个训练单元，每份回答只求一次分数。[原论文第 3.5 节](https://arxiv.org/pdf/2203.02155#page=8)

团队还从同一批供应商另招了没有参与制作训练数据的评价者。他们的选择呈现出相近的偏好倾向。作者注明，材料中超过 96% 为英文，标注员的来源、研究者给出的判断标准及提供问题的人群，共同限定了这些结果能代表谁。[研究者对偏好来源的说明](https://openai.com/index/instruction-following/#generalizing-to-broader-preferences)

## 五、监督者自己也会答错

2023 年 12 月 14 日发布 [Weak-to-strong generalization](https://openai.com/index/weak-to-strong-generalization/)。Collin Burns 等的论文 [Weak-to-Strong Generalization: Eliciting Strong Capabilities With Weak Supervision](https://arxiv.org/abs/2312.09390) 于同日首次提交。

研究者设想了一种监督困难。评价者的判断本身有错误，接受训练的模型却可能已经具备解决问题的知识。实验用一个小模型扮演这样的评价者。它先从有标准标签的数据中学习，再给一批未参与其训练的题目打标签。一个经过预训练的大模型随后从这些预测中学习，研究团队另外保留标准标签，用于判断大模型后来学到了什么。[论文第 3 节](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf#page=5)

研究团队将 22 个语言分类数据集整理为二选一题。小模型交出的标签带有它赋给每个选项的概率。国际象棋任务中，交出去的是当前棋局的第一步走法。涉及人类偏好的实验则取自 ChatGPT 奖励模型的内部训练材料，预测哪一份回答会被人选中。这部分实验止于偏好预测，没有继续训练一个依据该奖励作答的助手。[任务材料和预测对象](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf#page=7)

作者把小模型成绩到大模型接受标准标签训练后成绩之间的一段距离定为测量区间。训练中有一项附加目标，允许大模型在与小模型意见相左时仍对自身判断保持信心。使用最小监督模型和最大学习模型的组合时，22 项语言任务中，填补这段成绩差距的比例中位数接近 80%。这里的百分比表示填补了多大一段差距，无法直接读作答题正确率。[论文图 5](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf#page=10)

偏好预测材料中还出现过一种现象。大模型尚未把训练数据读完一遍，按人类标签计算的测试准确率就已经越过峰值。研究者把它与模仿监督者的系统性错误联系起来。这项研究使用的弱监督者仍然是模型，人类在超出自身判断能力的任务上会留下什么错误，并未在此被直接观测。[原论文第 5.1 节及图 7](https://cdn.openai.com/papers/weak-to-strong-generalization.pdf#page=12)

## 六、从奖励模型的选择反推评分细则

2026 年 3 月 11 日，Paloma Sodhi、Yueheng Li、Jessica Landon、Eric Wallace 和 Kai Chen 发布研究报告 [Interpreting Black Box Reward Models](https://openai.com/safety-alignment/argo/)。

这项名为 ARGO 的研究从一个已经训练好的奖励模型出发。面对同一问题下的两份回答，它能给出偏向其中一份的概率。研究者想知道，能否写出一份人看得懂的评分细则，让另一位评判者按照细则打分时，重现原模型的选择倾向。

每轮实验先产生若干份候选细则。一个固定的评判模型分别读入细则，对一批回答作出判断。研究者核算它给出的偏好概率与原奖励模型相合的程度，再据此训练负责起草细则的模型。上一轮哪些尝试得分高、哪些得分低，也会回到下一轮的起草材料中。报告图 2 记录了在留出数据上，每批高分细则能够复现多少次原模型的选择。[报告图 1、图 2](https://openai.com/safety-alignment/argo/#approach)

报告图 7 展示了一次网页审美判断。同样的内容换了两种视觉呈现，奖励模型选中了布局更受认可、却有按钮失灵的页面。由这一批网页判断提炼出的细则中，内容、排版和视觉层次占据了很大的权重。按钮是否真的能用，影响评分的程度相当有限。[网页样本及对应细则](https://openai.com/safety-alignment/argo/#frontend-reward-model-rubrics)

研究者指出，每个领域最终用一份细则描述许多不同情境，细节会在汇总中丢失。写出来的细则能够复现部分选择，人的原始判断理由仍然没有被逐条记录。至于修改其中一句评分标准之后，按新标准训练的模型究竟会怎样改变行为，报告也将其列为尚未确定的部分。[报告的局限说明](https://openai.com/safety-alignment/argo/#limitations)
