# 历史注记

自 20 世纪 70 年代起，指代消解就已成为自然语言处理的一部分（Woods et al. 1972, Winograd 1972）。篇章模型以及指代消解以实体为中心的基础，由 Karttunen（1969）在第 3 届 COLING 会议上提出，这一思想在语言学语义学中也发挥了作用（Heim 1982, Kamp 1981）。但真正探讨该模型计算层面的，是 Bonnie Webber 1978 年的博士论文及其后续工作（Webber 1983），它们对实体如何在篇章模型中得到表示、以及这些实体如何允准后续指称，给出了基础性的洞见。她提供的许多例子至今仍在挑战各种指称理论。

Hobbs 算法<sup>9</sup>是一种树搜索算法，它是一长串基于句法、用于在自然文本中稳健识别指称的方法中的第一个。Hobbs 算法的输入是一个待消解的代词，以及从篇章开头直到当前句为止各句的句法（成分）分析树。算法细节取决于所用的文法，但可以通过 Kehler et al.（2004）给出的简化版本来理解，该版本只搜索当前句和先前各句中的名词短语列表。这个简化的 Hobbs 算法按以下顺序搜索名词短语：“(i) 在当前句中从右向左搜索，从代词左侧的第一个 NP 开始；(ii) 在前一句中从左向右搜索；(iii) 在再前一句中从左向右搜索；(iv) 在当前句中从左向右搜索，从代词右侧的第一个名词组开始（用于处理下指）。第一个在数、性和人称上与代词一致的名词组被选为先行语”（Kehler et al., 2004）。

Lappin and Leass（1994）是一个颇具影响力的基于实体的系统，它用权重组合句法特征和其他特征；此后不久 Kennedy and Boguraev（1996）对其做了扩展，他们的系统无需完整的句法分析树。

大约在同一时期，Brennan et al.（1987）把中心理论（Grosz et al., 1995）应用于代词回指消解，随后出现了大量聚焦于中心理论在指代消解中应用的工作（Kameyama 1986, Di Eugenio 1990, Walker et al. 1994, Di Eugenio 1996, Strube and Hahn 1996, Kehler 1997a, Tetreault 2001, Iida et al. 2003）。Kehler and Rohde（2013）展示了如何把中心理论与代词解释的连贯性驱动理论结合起来。关于中心理论在度量篇章连贯性方面的应用，参见第 25 章。

作为美国 DARPA 资助的 MUC 系列会议一部分的指代消解评测提供了早期的标注指代数据集（1995 年的 MUC-6 语料和 1998 年的 MUC-7 语料），并为此后大量工作定下了基调：它们选择只关注最简单的同一性共指情形（忽略桥接、转喻、部分—整体等困难情形），并把研究社群引向监督式机器学习以及 MUC 指标（Vilain et al., 1995）这类评价指标。后来的 ACE 评测produced 了英语、汉语和阿拉伯语的标注指代语料库，被广泛用于模型训练和评估。

这些 DARPA 工作促使研究社群从 20 世纪 90 年代中期开始转向监督学习（Connolly et al. 1994, Aone and Bennett 1995, McCarthy and Lehnert 1995）。Soon et al.（2001）给出了一组基本特征，Ng and Cardie（2002b）对其做了扩展，其后 15 年间涌现出一系列机器学习模型。这些工作往往分别处理代词回指消解（Kehler et al. 2004, Bergsma and Lin 2006）、完整名词短语的指代消解（Cardie and Wagstaff 1999, Ng and Cardie 2002b, Ng 2005a）和定指名词短语指称（Poesio and Vieira 1998, Vieira and Poesio 2000），也有单独处理回指性检测（Bean and Riloff 1999, Bean and Riloff 2004, Ng and Cardie 2002a, Ng 2004）或单例检测（de Marneffe et al., 2015）的工作。

从指称对方法到指称排序方法的转变由 Yang et al.（2003）和 Iida et al.（2003）开创，他们提出了成对排序方法；Denis and Baldridge（2008）随后加以扩展，提出通过对所有先前指称做 softmax 来完成排序。把指称检测、回指性判断和指代消解放在单一端到端模型中联合完成的思想，源自以下几项工作：Ng（2005b）较早提出在指称排序中使用虚拟先行语，使“非指称性”成为指代分类器的一个候选选项；Denis 和 Baldridge 于 2007 年提出的联合系统，把回指性分类器的概率与指代概率结合起来；Denis and Baldridge（2008）的排序模型；以及 Rahman and Ng（2009）提出的用单一目标函数联合训练两个模型的方案。

简单的基于规则的指代消解系统在 2010 年代重新受到重视，部分原因在于它们能够以高精确率的方式编码基于实体的特征（Zhou et al. 2004b, Haghighi and Klein 2009, Raghunathan et al. 2010, Lee et al. 2011, Lee et al. 2013, Hajishirzi et al. 2013），但它们最终受制于无法处理正确解决普通名词指代所必需的语义。

向监督学习的回归带来了指称排序模型的一系列进展，这些模型也被扩展到神经架构中，例如用强化学习直接优化指代消解评价指标（Clark and Manning, 2016a），以及从跨度抽取开始一路做到底的端到端指代消解（Lee et al. 2017b, Zhang et al. 2018）。神经模型也被设计用来利用全局的实体级信息（Clark and Manning 2016b, Wiseman et al. 2016, Lee et al. 2018）。

指代消解还与第 11 章讨论的实体链接任务相关。指代消解可以为实体链接提供更多可能的表层形式，帮助链接到正确的维基百科页面；反过来，实体链接也可以帮助改进指代消解。考虑 Hajishirzi et al.（2013）给出的这个例子：

(24.81) [Michael Eisner]<sub>1</sub> and [Donald Tsang]<sub>2</sub> announced the grand opening of [[Hong Kong]<sub>3</sub> Disneyland]<sub>4</sub> yesterday. [Eisner]<sub>1</sub> thanked [the President]<sub>2</sub> and welcomed [fans]<sub>5</sub> to [the park]<sub>4</sub>.

把实体链接整合进指代消解，有助于引入百科知识（例如 Donald Tsang 是一位行政长官／总统这一事实）来帮助消解指称 the President。Ponzetto and Strube（2006, 2007）以及 Ratinov and Roth（2012）表明，从维基百科页面抽取的这类属性可以用来构建更丰富的指代消解实体指称模型。更近期的研究展示了如何联合完成实体链接与指代消解（Hajishirzi et al. 2013, Zheng et al. 2013），甚至把命名实体标注也一并联合完成（Durrett and Klein 2014）。

我们所介绍的指代消解任务包含一个简化假设：回指语与其先行语之间的关系是同一性关系，即两个共指的指称指向完全相同的篇章指称对象。在真实文本中，这种关系可能更为复杂，篇章指称对象的不同侧面可能被中和或被重新聚焦。例如，式（24.82）（Recasens et al., 2011）展示了一个转喻的例子，其中首都 Washington 被转喻地用来指称美国。式（24.83）—（24.84）给出了另外一些例子（Recasens et al., 2011）：

(24.82) a strict interpretation of a policy requires The U.S. to notify foreign dictators of certain coup plots ... Washington rejected the bid ...

(24.83) I once crossed that border into Ashgh-Abad on Nowruz, the Persian New Year. In the South, everyone was celebrating New Year; to the North, it was a regular day.

(24.84) In France, the president is elected for a term of seven years, while in the United States he is elected for a term of four years.

关于指代消解这些复杂情形的更多语言学讨论，参见 Pustejovsky（1991）、van Deemter and Kibble（2000）、Poesio et al.（2006）、Fauconnier and Turner（2008）、Versley（2008）和 Barker（2010）。

Ng（2017）对指代消解中的机器学习模型给出了一份有用的简明历史回顾。关于回指／指代消解，有三部出色的专著级综述，覆盖不同的时间段：Hirst（1981）（约 1981 年之前的早期工作）、Mitkov（2002）（1986—2001 年）和 Poesio et al.（2016）（2001—2015 年）。

Andy Kehler 撰写了本教材 2000 年第一版的篇章一章，我们以它为起点写成了第二版的相应章节；在第三版的这一指代消解章节中，仍留有一些 Andy 优美文字的痕迹。
