# 指代消解与实体链接
[原始 PDF](../../MinerU-Skill/ed3book_aug26_3a047d/split_pdf/24_Coreference_Resolution_and_Entity_Linking.pdf)

and even Stigand, the patriotic archbishop of Canterbury, found it advisable—”’ ‘Found WHAT?’ said the Duck.

‘Found IT,’ the Mouse replied rather crossly: ‘of course you know what “it” means.’ ‘I know what “it” means well enough, when I find a thing,’ said the Duck: ‘it’s generally a frog or a worm. The question is, what did the archbishop find?’

［“……就连爱国的坎特伯雷大主教斯蒂甘德也觉得这样做是明智的——”“觉得**什么**是明智的？”鸭子问。“觉得**它**是明智的，”老鼠没好气地回答，“你当然知道‘它’是什么意思。”“我当然很清楚‘它’是什么意思，”鸭子说，“我找到‘它’的时候，‘它’一般是只青蛙或者一条虫子。问题是，大主教到底找到了什么？”］

——Lewis Carroll，《爱丽丝漫游奇境》

语言处理有一个重要环节，就是弄清楚文本中谈论的是谁。请看下面这段话：

(24.1) Victoria Chen, CFO of Megabucks Banking, saw her pay jump to \$2.3 million, as the 38-year-old became the company’s president. It is widely known that she came to Megabucks from rival Lotsabucks.

这段话中每一个带下划线的短语，作者都用来指称一个名叫 Victoria Chen 的人。我们把 her 或 Victoria Chen 这类语言表达式称为**指称**（mention）或**指称表达式**（referring expression），而被指称的那个篇章实体（Victoria Chen）则称为**指称对象**（referent）。（为了区分指称表达式和它们的指称对象，我们把前者用斜体表示。）<sup>1</sup> 如果两个或更多指称表达式指向同一个篇章实体，就说它们**同指**（corefer）；因此在式 (24.1) 中，Victoria Chen 与 she 同指。

指代是自然语言处理的一个重要组成部分。一个对话系统刚刚告诉用户 “There is a 2pm flight on United and a 4pm one on Cathay Pacific”，那么当用户说 “I’ll take the second one” 时，它必须知道用户指的是哪一趟航班。一个利用维基百科回答有关 Marie Curie 问题的问答系统，必须知道 “She was born in Warsaw” 这句话里的 she 是谁。而一个从西班牙语这类允许省略代词的语言进行翻译的机器翻译系统，则必须利用前一句话中的指代信息，才能判断西班牙语句子 ‘“Me encanta el conocimiento”, dice.’ 应当译为 ‘“I love knowledge”, he says’ 还是 ‘“I love knowledge”, she says’。事实上，这个例子来自《El País》上一篇关于一位女教授的真实新闻报道，由于指代消解不准确，机器翻译把它误译成了 “he”（Schiebinger, 2013）。

自然语言处理系统（以及人类）是相对于一个**篇章模型**（discourse model）来解释语言表达式的（Karttunen, 1969）。篇章模型（图 24.1）是理解者在解释文本的过程中逐步构建起来的一个心理模型，其中包含文本所指称的各个实体的表示，以及这些实体的属性和它们之间的关系。当一个指称对象在篇章中首次被提到时，我们说它的表示被**唤起**（evoke）到模型中。在后续再次提到时，这个表示则从模型中被**访问**（access）。

![](../images/figure24.1.jpg)

**图 24.1 指称如何在篇章模型中唤起和访问篇章实体。**

在文本中指称一个此前已被引入篇章的实体，称为**回指**（anaphora），所使用的指称表达式则称为**回指语**（anaphor），或说它是**回指性的**（anaphoric）。<sup>2</sup> 因此在段落 (24.1) 中，代词 she 和 her 以及定指名词短语 the 38-year-old 都是回指性的。回指语与前面某个被称为**先行语**（antecedent）的指称同指（本例中是 Victoria Chen）。并非每个指称表达式都是先行语。在文本中只出现过一次的实体（例如 (24.1) 中的 Lotsabucks）称为**单例**（singleton）。

本章我们关注**指代消解**（coreference resolution）任务。指代消解就是判断两个指称是否同指，也就是判断它们是否指向篇章模型中的同一个实体（同一个篇章实体）。同指表达式的集合通常称为**指代链**（coreference chain）或**簇**（cluster）。例如，在处理 (24.1) 时，指代消解算法至少需要找出四条指代链，对应于图 24.1 篇章模型中的四个实体。

1. Victoria Chen, her, the 38-year-old, She

2. Megabucks Banking, the company, Megabucks

3. {her pay}

4. Lotsabucks

请注意，指称是可以嵌套的；例如指称 her 在句法上是另一个指称 her pay 的一部分，而后者指向一个完全不同的篇章实体。

因此，指代消解包含两个任务（尽管二者常常联合完成）：(1) 识别出各个指称；(2) 把它们聚类成指代链／篇章实体。

我们说过，如果两个指称关联到同一个篇章实体，它们就同指。但我们往往还想更进一步，判断与这个篇章实体相关联的是哪个真实世界中的实体。例如，指称 Washington 可能指美国的一个州，也可能指首都，还可能指 George Washington 这个人；对每一种情况，句子的解释显然会大不相同。**实体链接**（entity linking）（Ji and Grishman, 2011）或**实体消解**（entity resolution）任务，就是把一个篇章实体映射到某个真实世界的个体上。<sup>3</sup> 我们通常通过映射到一个**本体**（ontology）来实现实体链接或消解：本体是世界上实体的一个清单，比如地名录（附录 H）。用于这项任务的最常见本体大概就是维基百科了；每个维基百科页面都可以作为某个特定实体的唯一标识。于是，**维基化**（wikification）这一实体链接任务（Mihalcea and Csomai, 2007）就是判断某个指称所指的是与哪个个体相对应的维基百科页面。不过实体链接可以基于任何本体来做；例如如果我们有一个基因本体，就可以把文本中提到的基因链接到本体中已消歧的基因名称上。

在接下来的几节里，我们将更详细地介绍指代消解任务，并考察各种消解架构。我们还会介绍两种用于实体链接任务的架构。

不过在讨论算法之前，我们先提一提几个重要任务，它们在本章末尾只会被简略地涉及。首先是著名的 **Winograd Schema** 问题（之所以这样称呼，是因为 Terry Winograd 在其博士论文中最早指出了这类问题）。这些实体指代消解问题被设计得难以用本章所描述的消解方法解决，而它们所需要的那种真实世界知识，使它们成了自然语言处理的一类挑战性任务。例如，考虑判断下面例子中代词 they 的正确先行语这一任务：

(24.2) The city council denied the demonstrators a permit because

a. they feared violence.

b. they advocated violence.

要确定代词 they 的正确先行语，需要理解第二个分句意在解释第一个分句，还需要知道市议会（city councils）也许比示威者（demonstrators）更可能害怕暴力，而示威者则可能更倾向于鼓吹暴力。解决 Winograd Schema 问题需要找到表示或发现这些必要的真实世界知识的方法。

本章不会讨论的另一个相关任务是**事件指代**（event coreference），即判断两个事件指称（例如下面这两个来自 ECB+ 语料库的句子中的 buy 和 acquisition）是否指向同一个事件：

(24.3) AMD agreed to [buy] Markham, Ontario-based ATI for around \$5.4 billion in cash and stock, the companies announced Monday.

(24.4) The [acquisition] would turn AMD into one of the world’s largest providers of graphics chips.

事件指称比实体指称难检测得多，因为它们既可以是动词性的，也可以是名词性的。一旦检测出来，用于实体的那些指称对模型和指称排序模型通常也可以应用到事件上。

还有一类更复杂的指代是**篇章指示**（discourse deixis）（Webber, 1988），其中回指语回指的是一个篇章片段，而这样的片段可能相当难以界定或归类，比如下面改编自 Webber (1991) 的例 (24.5)：

(24.5) According to Soleil, Beau just opened a restaurant

a. But that turned out to be a lie.

b. But that was false.

c. That struck me as a funny way to describe the situation.

在 (24.5a) 中，that 的指称对象是一个言语行为（见第 26 章），在 (24.5b) 中是一个命题，而在 (24.5c) 中则是一种描述方式。本章不给出处理这类困难的非名词性先行语的算法，相关综述可参见 Kolhatkar et al. (2018)。
