# 语义角色标注
[原始 PDF](../../MinerU-Skill/ed3book_aug26_3a047d/split_pdf/22_Semantic_Role_Labeling.pdf)

“谁、做了什么、在哪里、何时、用什么、为什么、怎样做”

——七要素，相传出自 Hermagoras 与 Aristotle（Sloan, 2010）

大约在公元前 7 世纪至前 4 世纪之间，印度语法学家 Pāṇini（波你尼）写下了一部关于梵语语法的著名论著《Aṣṭādhyāyī》（“八章书”），这部著作被誉为“人类智慧最伟大的丰碑之一”（Bloomfield, 1933, 11）。该书以 3959 条经句（sutra）的形式描述了梵语的语言规律，每一条都极为凝练（因为它必须被背诵下来！），共同表达出一套形式规则系统的各个部分，出色地预示了现代形式语言理论的机制（Penn and Kiparsky, 2012）。其中有一组规则描述了 kāraka，即动词与名词论元之间的语义关系，也就是施事、工具、终点之类的角色。就我们所知，Pāṇini 的工作是最早对事件及其参与者的语言表现形式进行建模的成果。

![](../images/4df661d90c097c589866a0245b9cd44dbb7f9a1f77f5a9869a6bb53a340f6094.jpg)

理解参与者与事件之间的关系这一任务——也就是能够回答“谁对谁做了什么”（或许还包括“何时、何地”）这个问题——是自然语言处理的一个核心问题。

让我们把时间向前推进两千五百年来到今天，考虑一个非常平常的目标：理解一段关于 XYZ 公司购入股票的文本。这一购买事件及其参与者可以由种类繁多的表层形式来描述。事件既可以由动词（sold、bought）描述，也可以由名词（purchase）描述；而 XYZ Corp 可以是（bought 的）句法主语、（sold 的）间接宾语，也可以与名词 purchase 构成属格或名词复合结构——尽管从概念上说，它在所有这些句子中扮演的是同一个角色：

• XYZ corporation bought the stock.

• They sold the stock to XYZ corporation.

• The stock was bought by XYZ corporation.

• The purchase of the stock by XYZ corporation...

• The stock purchase by XYZ corporation...

本章我们将介绍一个能够刻画上述句子之间共性的表示层次：存在一个购买事件，参与者是 XYZ Corp 和某些股票，而 XYZ Corp 是买方。这类**浅层语义表示**（shallow semantic representation），即**语义角色**（semantic role），表达的是谓词的论元在事件中所承担的角色，它们被编纂在 PropBank 和 FrameNet 这样的数据库中。我们将介绍**语义角色标注**（semantic role labeling），即为句子中的片段指派角色的任务；以及**选择限制**（selectional restriction），即谓词对其论元所表达的偏好，例如 eat 的受事一般是可食用的东西。
