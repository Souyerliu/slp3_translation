# 信息抽取：关系、事件与时间
[原始 PDF](../../MinerU-Skill/ed3book_aug26_3a047d/split_pdf/21_Information_Extraction_Relations_Events_and_Time.pdf)

时间会说明一切。

——Jane Austen，《劝导》

设想你是一家投资公司的分析师，负责跟踪航空公司股票。你接到的任务是确定航空公司宣布提价与其股票次日表现之间是否存在关系、存在何种关系。股价的历史数据很容易获得，但航空公司的公告呢？你至少需要知道航空公司的名称、拟议提价的性质、公告的日期，可能还需要知道其他航空公司的反应。所幸，这些都可以在下面这样的新闻报道中找到：

Citing high fuel prices, United Airlines said Friday it has increased fares by \$6 per round trip on flights to some cities also served by lower-cost carriers. American Airlines, a unit of AMR Corp., immediately matched the move, spokesman Tim Wagner said. United, a unit of UAL Corp., said the increase took effect Thursday and applies to most routes where it competes against discount carriers, such as Chicago to Dallas and Denver to San Francisco.

本章介绍从文本中抽取有限类型语义内容的技术。**信息抽取**（information extraction，IE）这一过程把嵌在文本中的非结构化信息转换成结构化数据，例如用于填充关系数据库以便进一步处理。

我们从**关系抽取**（relation extraction）任务开始：找出并分类文本中所提及实体之间的语义关系，例如 child-of（X 是 Y 的孩子）、部分—整体关系或地理空间关系。关系抽取与填充关系数据库密切相关；而**知识图谱**（knowledge graphs）——即结构化关系知识的数据集——则是搜索引擎向用户呈现信息的一种有用方式。

接下来讨论**事件抽取**（event extraction），即找出这些实体所参与的事件；在我们的示例文本中，就是 United 和 American 的提价事件，以及 said 和 cite 这样的报道事件。事件还位于时间之中，发生在特定的日期或时刻，而且事件之间可以有时间关系：彼此先后发生或同时发生。我们需要识别 Friday、Thursday 或 two days from now 这样的**时间表达式**（temporal expressions）以及 3:30 P.M. 这样的时刻，并把它们**归一化**（normalize）到具体的日历日期或时间上。我们需要把 Friday 关联到 United 发布公告的时间，把 Thursday 关联到前一天的提价，还需要生成一条时间线：United 的公告在提价之后，而 American 的公告又在这两个事件之后。

与之相关的**模板填充**（template filling）任务，是在文档中找出反复出现的定型事件或情境，并填写模板的槽位。这些槽位填充物可以是直接从文本中抽取的文本片段，也可以是通过额外处理推断出来的概念，如时间、金额或本体中的实体。我们的航空公司文本就呈现了这样一种定型情境：航空公司常常先提价，然后观望竞争对手是否跟进。这里我们可以把 United 认定为最先提价的领头航空公司，\$6 为金额，Thursday 为生效日期，American 为跟进的航空公司，从而得到如下填好的模板：

![](../images/figure21.1.jpg)

**图 21.1 ACE 关系抽取任务所使用的 17 种关系。**

<table><tr><td rowspan="4">FARE-RAISE ATTEMPT:</td><td>LEAD AIRLINE:</td><td>UNITED AIRLINES</td></tr><tr><td>AMOUNT:</td><td>$6</td></tr><tr><td>EFFECTIVE DATE:</td><td>2006-10-26</td></tr><tr><td>FOLLOWER:</td><td>AMERICAN AIRLINES</td></tr></table>
