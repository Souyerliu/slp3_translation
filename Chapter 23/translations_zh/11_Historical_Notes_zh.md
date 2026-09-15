# 历史注记

用形式化方式表示词语主观意义的思想，始于 Osgood et al.（1957）——正是这项开创性研究首次提出了第 5 章所述的意义向量空间模型。Osgood et al.（1957）让被试在若干量表上对词语打分，并对评分做因子分析。他们发现的最显著因子是评价维度，它能区分 good/bad、valuable/worthless、pleasant/unpleasant 这类词对。这项工作影响了内容分析领域早期情感与情绪意义词典的开发（Stone et al., 1966）。

Wiebe（1994）开启了一条颇具影响力的文本主观性检测研究路线，起点是识别主观句以及文中被描写为持有私人状态、信念或态度的主观人物。诸如 Hatzivassiloglou and McKeown（1997）的极性词典这类学习得到的情感词典，被证明是主观性检测中的有用特征（Hatzivassiloglou and Wiebe 2000；Wiebe 2000）。

sentiment（情感倾向）这一术语似乎是 Das and Chen（2001）在 2001 年引入的，用以描述通过考察股票交易留言板上的词语来度量市场情绪的任务。在同一篇论文中，Das and Chen（2001）还提出了使用情感词典。词典中的词表是人工创建的，但每个词都会被赋予权重，权重依据该词对特定类别（比如买入还是卖出）的区分能力而定，做法是最大化类间差异、最小化类内差异。sentiment 这一术语以及词典的使用很快流行开来（例如 Turney 2002 等）。Pang et al.（2002）首次展示了不使用情感词典、直接使用全部词语的威力；另见 Wang and Manning（2012）。

我们所描述的大多数用于扩充情感词典的半监督方法，都借鉴了一个早期思想：同义词和反义词往往共现于同一个句子中（Miller and Charles 1991；Justeson and Katz 1991；Riloff and Shepherd 1997）。另一些学习情感意义线索的半监督方法则依赖信息抽取技术，例如 AutoSlog 模式抽取器（Riloff and Wiebe, 2003）。基于图的情感分析算法最早由 Hatzivassiloglou and McKeown（1997）提出，图传播随后成为一种标准方法（Zhu and Ghahramani 2002；Zhu et al. 2003；Zhou et al. 2004a；Velikovich et al. 2010）。众包也可以用来过滤半监督词典学习的结果，从而提高精确率（Riloff and Shepherd 1997；Fast et al. 2016）。

近期的大量工作聚焦于如何学习直接编码情感倾向或其他属性的嵌入，例如 Rothe et al.（2016）的 DENSIFIER 算法，它学习对嵌入空间做变换，使其聚焦于情感（或其他）信息。
