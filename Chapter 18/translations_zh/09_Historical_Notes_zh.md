# 历史注记

可能最早的词性标注器是宾夕法尼亚大学 Zellig Harris 的“变换与篇章分析项目”（Transformations and Discourse Analysis Project，TDAP）解析器的一部分。该项目在 1958 年 6 月至 1959 年 7 月间实现（Harris, 1962），不过更早的系统已经使用词性词典。TDAP 使用 14 条手写规则进行词性消歧；它使用词性标签序列以及词语标签的相对频率，预示了现代算法。该解析器本质上是有限状态转换器的级联；关于重新实现，见 Joshi and Hopely（1999）和 Karttunen（1999）。

Klein 和 Simmons（1963）的 Computational Grammar Coder（CGC）包含三个组件：词典、形态分析器和上下文消歧器。这个包含 1,500 个词的词典只列出功能词及其他不规则词。形态分析器使用屈折和派生后缀来赋予词性类别。系统先对词语运行这些组件，生成候选词性；然后依靠周围无歧义词组成的“岛”，通过 500 条上下文规则对候选词性消歧。例如，一条规则规定，在 ARTICLE 和 VERB 之间只允许出现 ADJ-NOUN、NOUN-ADVERB 或 NOUN-NOUN 序列。TAGGIT 标注器（Greene and Rubin, 1971）采用与 Klein 和 Simmons（1963）相同的架构，但使用了更大的词典和更多标签（87 个）。TAGGIT 被应用于 Brown 语料库；根据 Francis and Kucera（1982，第 9 页），它准确标注了语料库的 77%，其余部分随后由人工标注。所有这些早期算法都基于两阶段架构：首先用词典为每个词赋予一组可能的词性，然后用手写消歧规则逐步缩小集合，为每个词留下唯一词性。

Stolz et al.（1965）在标注中使用了概率，Bahl 和 Mercer（1976）勾勒出了一个带维特比解码的完整概率标注器。Lancaster-Oslo/Bergen（LOB）语料库是 Brown 语料库的英式英语对应物；20 世纪 80 年代初，人们使用 CLAWS 标注器为它添加标签（Marshall 1983；Marshall 1987；Garside 1987）。CLAWS 是一种近似简化 HMM 标注器的概率算法。它使用标签二元概率，但不存储每个标签的词语似然，而是将标签标记为罕见（$P(\\text{tag}|\\text{word})<.01$）、不常见（$P(\\text{tag}|\\text{word})<.10$）或通常频繁（$P(\\text{tag}|\\text{word})>.10$）。

DeRose（1988）开发了一种准 HMM 算法，其中包括动态规划的使用，但它计算的是 $P(t|w)P(w)$，而不是 $P(w|t)P(w)$。同年，Church（1988, 1989）的概率 PARTS 标注器可能是第一个实现的 HMM 标注器；Church（1989）正确地描述了它，不过 Church（1988）把计算错误地写成了 $P(t|w)P(w)$，而不是 $P(w|t)P(w)$。Church（个人通信）解释说，他是为了教学目的而作了简化，因为使用 $P(t|w)$ 会让“以近似标准形式存储词典”的想法显得更容易理解。

后来的标注器明确引入了隐马尔可夫模型（Kupiec 1992；Weischedel et al. 1993；Schutze and Singer 1994）。Merialdo（1994）表明，完全无监督的 EM 算法在词性标注任务上表现不佳，依赖人工标注数据很重要。Charniak et al.（1993）展示了最频繁标签基线的重要性；本章上面给出的 92.3% 数字来自 Abney et al.（1999）。关于 HMM 标注器的实现细节，包括扩展到三元上下文和使用复杂的未知词特征，参见 Brants（2000）；其性能仍接近最先进的标注器。

Ratnaparkhi（1996）将逻辑线性模型引入词性标注，并提出名为 MXPOST 的系统，实现了最大熵马尔可夫模型（MEMM），即 CRF 的一个稍简单的版本。大致在同一时期，序列标注器被用于命名实体标注任务：最初使用 HMM（Bikel et al., 1997）和 MEMM（McCallum et al., 2000），CRF 出现后（Lafferty et al. 2001）也被用于 NER（McCallum and Li, 2003）。随后研究者广泛探索了各种特征（Zhou et al., 2005）。NER 的神经方法主要源自 Collobert et al.（2011）的先驱性结果，他们在卷积网络之上加入了 CRF。之后不久，以词嵌入和字符嵌入为输入的双向 LSTM 成为 NER 的标准神经算法（Huang et al. 2015；Ma and Hovy 2016；Lample et al. 2016）；再后来又使用了 Transformer 和 BERT。

使用字母后缀处理未知词的想法由来已久；Klein 和 Simmons（1963）的早期系统检查了长度为 1–5 的所有词尾后缀。第 416 页介绍的未知词特征主要来自 Ratnaparkhi（1996），并由 Toutanova et al.（2003）和 Manning（2011）扩展。

当前最先进的词性标注器使用神经算法：双向 RNN，或 BERT 等 Transformer；见第 14 章至第 9 章。HMM（Brants 2000；Thede and Harper 1999）和 CRF 标注器的准确率可能只略低一些。

Manning（2011）研究了高性能标注器（Toutanova et al., 2003）剩余的 2.7% 错误。他认为，其中三分之一到一半的错误来自训练数据中的错误或不一致；三分之一可能可以通过更丰富的语言学模型解决；剩余错误则源于任务定义不充分或不明确。

监督式标注高度依赖由专家手工标注的领域内训练数据。放宽这一假设的方法包括：把词聚类为类似词性的类别的无监督算法（Christodoulopoulos et al., 2010 总结了这方面工作），以及结合有标签和无标签数据的方法，例如协同训练（Clark et al. 2003；Søgaard 2010）。

关于词性的历史注记，参见 Householder（1995）；关于 Brown 标签集和其他标签集的来源，参见 Sampson（1987）和 Garside et al.（1997）。
