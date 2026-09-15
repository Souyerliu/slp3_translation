# 练习

**18.1** 找出下列使用宾州树库标签集标注的句子中的一个标注错误：

1. I/PRP need/VBP a/DT flight/NN from/IN Atlanta/NN

2. Does/VBZ this/DT flight/NN serve/VB dinner/NNS

3. I/PRP have/VB a/DT friend/NN living/VBG in/IN Denver/NNP

4. Can/VBP you/PRP list/VB the/DT nonstop/JJ afternoon/NN flights/NNS

**18.2** 使用宾州树库标签集为下列 Damon Runyon 短篇小说中的每个词标注词性。可以忽略标点。一些句子相当难；尽力而为。

1. It is a nice night.

2. This crap game is over a garage in Fifty-second Street. . .

3. . . . Nobody ever takes the newspapers she sells . . .

4. He is a tall, skinny guy with a long, sad, mean-looking kisser, and a mournful voice.

5. . . . I am sitting in Mindy’s restaurant putting on the gefillte fish, which is a dish I am very fond of, . . .

6. When a guy and a doll get to taking peeks back and forth at each other, why there you are indeed.

**18.3** 将你在上一练习中的标签与一两位朋友的答案进行比较。你们在哪些词上分歧最大？为什么？

**18.4** 实现“最可能标签”基线。找一个词性标注训练集，用它计算每个词的标签，使 $p(t|w)$ 最大。你需要实现一个简单的分词器来处理句子边界。首先假设所有未知词都是 NN，并分别计算已知词和未知词上的错误率。然后至少编写五条规则，以更好地标注未知词，并展示错误率的差异。

**18.5** 构建一个二元 HMM 标注器。你需要一个词性标注语料库。首先把语料库分为训练集和测试集。直接在人工标注数据上，用带标签的训练集训练 HMM 标注器的转移概率和观测概率。然后实现维特比算法，以便对测试句子解码。最后在测试集上运行算法，报告错误率，并将其性能与最频繁标签基线进行比较。

**18.6** 对你的标注器进行错误分析。构建混淆矩阵，调查最常见的错误。提出一些特征，以改进标注器在这些错误上的性能。

**18.7** 开发一组正则表达式，用于识别第 416 页介绍的词形特征。

**18.8** 本章给出的 BIO 及其他标注方案并不是唯一可能的方案。例如，可以只在相邻实体之间存在歧义时才使用 B 标签。为你的 NER 系统提出一组新的 BIO 标签。进行实验，并将其性能与本章介绍的方案进行比较。

**18.9** 艺术作品的名称（书籍、电影、电子游戏等）与本章讨论的命名实体种类很不相同。从某个基于 Web 的来源（例如 gutenberg.org、amazon.com、imdb.com 等）中收集某一类别艺术作品名称的清单。分析清单，并举例说明其中的名称可能以哪些方式给本章所述技术带来问题。

**18.10** 针对上一练习收集的名称类别开发一个 NER 系统。在可能包含这些命名实体的文本集合上评估系统。
