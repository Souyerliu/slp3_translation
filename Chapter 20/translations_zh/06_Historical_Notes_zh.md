# 历史注记

基于依存的文法研究路径比相对晚近的短语结构文法（成分文法）要古老得多，后者只能追溯到 20 世纪。依存文法可上溯至公元前 7 世纪至前 4 世纪之间的印度语法学家 Pāṇini，以及古希腊的语言学传统。当代各种依存文法理论都大量借鉴了 Tesnière（1959）在 20 世纪的工作。

使用依存文法进行自动句法分析，最早是由 David Hays 领导的兰德公司（RAND Corporation）早期机器翻译工作引入计算语言学的。这项依存句法分析工作与成分句法分析工作并行推进，并且明确使用文法来指导分析过程。在这一早期阶段之后，依存句法分析方面的计算研究在随后几十年中时断时续。这一时期针对英语的依存分析器中，值得注意的实现包括 Link Grammar（Sleator and Temperley, 1993）、Constraint Grammar（Karlsson et al., 1995）和 MINIPAR（Lin, 2003）。

随着大规模基于依存的树库的出现，以及本章所述数据驱动方法的随之兴起，依存句法分析在 20 世纪 90 年代末迎来了一次重大复兴。Eisner（1996）基于从宾州树库（Penn Treebank）导出的双词汇化文法，提出了一种高效的动态规划依存分析方法。Covington（2001）提出了逐词进行的确定性方法，它构成了当前基于转移方法的基础。Yamada and Matsumoto（2003）与 Kudo and Matsumoto（2002）把移进—归约范式以及支持向量机形式的有监督机器学习一并引入了依存句法分析。

基于转移的句法分析源自最初为分析程序设计语言而开发的移进—归约分析算法（Aho and Ullman, 1972）。移进—归约分析同样要用到上下文无关文法：输入词符被依次移进栈中，栈顶的两个元素与文法规则的右部进行匹配；一旦匹配成功，栈上被匹配的元素就被所匹配规则左部的非终结符替换（归约）。在基于转移的依存句法分析中，我们跳过了文法，并把归约操作改为在一个词与其中心词之间添加一条依存关系。

Nivre（2003）定义了现代的、确定性的、基于转移的依存句法分析方法。Nivre 及其同事的后续工作对众多转移系统、训练方法以及处理非投射语言的方法进行了形式化和性能分析（Nivre and Scholz 2004；Nivre 2006；Nivre and Nilsson 2005；Nivre et al. 2007b；Nivre 2007）。神经方法由 Chen and Manning（2014）开创，并由 Kiperwasser and Goldberg（2016）、Kulmizev et al.（2019）加以扩展。

基于图的最大生成树依存分析方法由 McDonald et al. 2005a、McDonald et al. 2005b 引入。神经分类器则由 Kiperwasser and Goldberg（2016）引入。

长期开展的布拉格依存树库（Prague Dependency Treebank）项目（Hajič, 1998）是直接为语料库标注多层形态、句法和语义信息的最重要努力。PDT 3.0 包含超过 150 万个词符（Bejček et al., 2013）。

通用依存（Universal Dependencies，UD）（de Marneffe et al., 2021）是一个开放的社区项目，旨在建立一套依存树库标注框架，目前已涵盖 100 多种语言中的近 200 个树库。UD 标注方案是从若干各自独立的工作中演化而来的，包括斯坦福依存（Stanford dependencies）（de Marneffe et al. 2006；de Marneffe and Manning 2008；de Marneffe et al. 2014）、Google 的通用词性标记集（Petrov et al., 2012），以及用于形态句法标记集的 Interset 中间语（Zeman, 2008）。

自然语言学习会议（CoNLL）多年来举办了一系列与依存句法分析相关的有影响力的共享任务（Buchholz and Marsi 2006；Nivre et al. 2007a；Surdeanu et al. 2008；Hajič et al. 2009）。较近期的评测则关注分析器在形态丰富的语言上的鲁棒性（Seddah et al., 2013），以及社交媒体、文本和口语等非规范语言形式（Petrov and McDonald, 2012）。Choi et al.（2015）给出了 10 个依存分析器在一系列指标上的性能分析，并介绍了鲁棒的分析器评估工具 DEPENDABLE。
