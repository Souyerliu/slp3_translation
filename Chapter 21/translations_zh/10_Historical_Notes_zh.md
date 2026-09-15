# 历史注记

信息抽取的最早工作是在 Frump 系统的背景下处理模板填充任务（DeJong, 1982）。后续研究受到美国政府资助的 MUC 系列会议的推动（Sundheim 1991；Sundheim 1992；Sundheim 1993；Sundheim 1995）。CIRCUS 系统（Lehnert et al., 1991）和 SCISOR（Jacobs and Rau, 1990）等早期 MUC 系统颇具影响力，并启发了 FASTUS（Hobbs et al., 1997）等后来的系统。Chinchor et al.（1993）描述了 MUC 的评测技术。

由于把系统从一个领域移植到另一个领域相当困难，研究重心转向了机器学习方法。信息抽取的早期监督学习方法（Cardie 1993；Cardie 1994；Riloff 1993；Soderland et al. 1995；Huffman 1996）着眼于把知识获取过程自动化，主要面向基于有限状态规则的系统。这些方法的成功，加上更早时候基于 HMM 的语音识别的成功，促成了序列标注的应用（HMM：Bikel et al. 1997；MEMM：McCallum et al. 2000；CRF：Lafferty et al. 2001），以及对特征的广泛探索（Zhou et al., 2005）。神经网络方法则源自 Collobert et al.（2011）的开创性成果，他们在卷积网络之上应用了 CRF。

该领域的进展持续受到带共享基准数据集的正式评测的推动，其中包括 2000–2007 年针对命名实体识别、关系抽取和时间表达式的自动内容抽取（ACE）评测<sup>1</sup>、针对槽位填充（为给定实体抽取年龄、出生地、配偶等属性即"槽位"）等关系抽取任务的 KBP（知识库填充）评测（Ji et al. 2010；Surdeanu 2013），以及一系列 SemEval 研讨会（Hendrickx et al., 2009）。

半监督关系抽取最早由 Hearst（1992b）提出，并被 AutoSlog-TS（Riloff, 1996）、DIPRE（Brin, 1998）、SNOWBALL（Agichtein and Gravano, 2000）以及 Jones et al.（1999）等系统加以扩展。我们所描述的远程监督算法取自 Mintz et al.（2009），他们首次使用了"远程监督"这一术语（该说法是 Chris Manning 向他们建议的）；不过类似的想法早已出现在 Craven and Kumlien（1999）与 Morgan et al.（2004）等更早的系统中，当时称为**弱标注数据**（weakly labeled data），也出现在 Snow et al.（2005）以及 Wu and Weld（2007）中。众多扩展工作包括 Wu and Weld（2010）、Riedel et al.（2010）和 Ritter et al.（2013）。开放式信息抽取系统包括 KNOWITALL（Etzioni et al., 2005）、TextRunner（Banko et al., 2007）和 REVERB（Fader et al., 2011）。关于一种兼具远程监督与开放式信息抽取优点的通用模式，参见 Riedel et al.（2013）。
