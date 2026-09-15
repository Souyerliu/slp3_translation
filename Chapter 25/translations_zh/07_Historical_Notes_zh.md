# 历史注记

连贯关系的思想源自多位学者各自独立的探索，其中包括 Hobbs（1979）提出的连贯关系对听者起推理作用的观点，以及 Mann and Thompson（1987）对长篇文本篇章结构的考察。研究连贯关系及其抽取的其他路径还包括切分式篇章表示理论（SDRT）（Asher and Lascarides 2003；Baldridge et al. 2007）和语言学篇章模型（Polanyi 1988；Scha and Polanyi 1988；Polanyi et al. 2004）。Wolf and Gibson（2005）主张连贯结构中包含交叉的括号配对，因而无法表示为树，他们转而提出了一种图表示。Hovy（1990）汇编了文献中提出过的 350 多种关系。

RST 分析最早由 Marcu（1997）提出，早期工作是基于规则的，关注篇章标记（Marcu, 2000a）。RST 篇章树库的建立（Carlson et al. 2001；Carlson and Marcu 2001）使得各类机器学习算法成为可能，最早是 Marcu（1999）用决策树选择动作的移进—归约分析器，随后出现了种类繁多的机器学习分析方法（Soricut and Marcu 2003；Sagae 2009；Hernault et al. 2010；Feng and Hirst 2014；Surdeanu et al. 2015；Joty et al. 2015）以及组块器（Sporleder and Lapata, 2005）。Subba and Di Eugenio（2009）把复杂的语义信息整合进了 RST 分析。Ji and Eisenstein（2014）最先把神经模型用于 RST 分析，由此催生了现代的一系列神经 RST 模型（Li et al. 2014；Li et al. 2016；Braud et al. 2017；Yu et al. 2018 等），以及神经切分器（Wang et al. 2018b）和神经 PDTB 分析模型（Ji and Eisenstein 2015；Qin et al. 2016；Qin et al. 2017）。

Barzilay and Lapata（2005）开创了把自监督用于连贯建模的思路：训练一个连贯模型，让它区分句子的真实顺序与随机打乱的排列。Li et al.（2014）最先把这一范式应用于神经句子表示，此后出现了许多神经自监督模型（Li and Jurafsky 2017；Logeswaran et al. 2018；Lai and Tetreault 2018；Xu et al. 2019；Iter et al. 2020）。

全局连贯的另一个方面是文本的全局主题结构，即主题在文档展开过程中如何发生转移。Barzilay and Lee（2004）引入了一个用于刻画连贯之主题的 HMM 模型，后续工作扩展了这一直觉（Soricut and Marcu 2006；Elsner et al. 2007；Louis and Nenkova 2012；Li and Jurafsky 2017）。

显式篇章连接词与隐式篇章连接词之间的关系一直是富有成果的研究课题。Marcu and Echihabi（2002）最先提出利用带显式关系的句子为隐式关系提供训练数据：去掉显式关系，再尝试重新预测它们，以此提升隐式连接词上的性能；这一想法后来被 Sporleder and Lascarides（2005）、Pitler et al.（2009）和 Rutherford and Xue（2015）加以完善。这种关系也可以用来构建具有篇章感知能力的表示。DisSent 算法（Nie et al., 2019）把预测两个句子之间的显式篇章标记设定为一项任务。他们表明，为擅长该任务而学到的表示，同样可以作为强大的句子表示用于其他篇章任务。

基于实体的连贯这一思想似乎在 20 世纪 70 年代中期于多个领域同时出现：功能语言学（Chafe, 1976）、篇章加工心理学（Kintsch and Van Dijk, 1978），以及 Grosz、Sidner、Joshi 及其同事大致同期的工作。Grosz（1977a）研究了会话参与者在篇章展开过程中所维持的注意焦点。她定义了两个层次的焦点：与整段篇章相关的实体被称为处于全局焦点（global focus），而处于局部焦点（即对某个特定话语最为核心）的实体则被称为处于即时焦点（immediate focus）。Sidner（1979, 1983）描述了一种追踪（即时）篇章焦点的方法，以及如何用它来消解代词和指示性名词短语。她区分了当前篇章焦点与潜在焦点，二者分别是中心理论中后向中心与前向中心的前身。中心方法的名称及其更深的渊源来自 Joshi and Kuhn（1979）与 Joshi and Weinstein（1981）的论文，他们探讨了即时焦点与将当前话语整合进篇章模型所需推理之间的关系。Grosz et al.（1983）把这项工作与 Sidner 和 Grosz 的先前工作整合起来。由此产生了一份关于中心理论的手稿，它自 1986 年起就广为流传，但直到 Grosz et al.（1995）才正式发表。Walker et al.（1998）收录了一批关于中心理论的论文。关于中心理论及其参数化的更深入探讨，参见 Karamanis et al.（2004）和 Poesio et al.（2004）；关于中心理论在指代消解中的应用，参见第 24 章的历史部分。

基于实体连贯的网格模型最早由 Barzilay and Lapata（2005）提出，它借鉴了 Lapata（2003）和 Barzilay 的早期工作，随后由他们本人（Barzilay and Lapata, 2008）以及其他学者加以扩展，包括增加额外特征（Elsner and Charniak 2008, 2011；Feng et al. 2014；Lin et al. 2011）、把实体投射到整段篇章的全局图中的模型（Guinaudeau and Strube 2013；Mesgar and Strube 2016），以及用于刻画更长距离实体依赖的卷积模型（Nguyen and Joty, 2017）。

篇章连贯理论还被用于解释篇章层面语言现象的算法之中，包括动词短语省略与空缺句（Asher 1993；Kehler 1993），以及时态解释（Lascarides and Asher 1993；Kehler 1994；Kehler 2000）。关于连贯关系与篇章连接词之间关系的详尽考察，可参见 Knott and Dale（1994）。

关于篇章加工与篇章结构的有用综述包括 Stede（2011）和 Webber et al.（2012）。

Andy Kehler 撰写了本教材 2000 年第一版的“篇章”一章，我们以它为起点写出了第二版的相应章节；在第三版的这一连贯章中，仍留有 Andy 优美文笔的一些痕迹。
