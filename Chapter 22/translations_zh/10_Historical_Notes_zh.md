# 历史注记

尽管语义角色的思想可以追溯到 Pāṇini，但把它重新引入现代语言学的是 Gruber（1965）、Fillmore（1966）和 Fillmore（1968）。Fillmore 是在研读 Lucien Tesnière 的开创性著作《结构句法基础》（Éléments de Syntaxe Structurale；Tesnière, 1959）时开始对论元结构产生兴趣的——正是在这本书中，“依存”这一术语被提出，依存文法的基础也由此奠定。沿用 Tesnière 的术语，Fillmore 最初把论元角色称为 actants（Fillmore, 1966），但很快改用了 case（格）这一术语（参见 Fillmore, 2003），并提出了一份可由谓词论元承担的语义角色（或曰格）的通用清单（Agent、Patient、Instrument 等）。动词在词典中会连同它的格框架一起列出，即必有（或可选）的格论元清单。

语义角色可以提供一个中间层次的语义表示，帮助从句法分析结构映射到更深层、更完整的意义表示——这一思想很快被自然语言处理领域采纳，人们为机器翻译（Wilks, 1973）、问答（Hendrix et al., 1973）、口语处理（Nash-Webber, 1975）和对话系统（Bobrow et al., 1977）构建了抽取格框架的系统。通用的语义角色标注器也随之出现。最早的一批（Simmons, 1973）先用 ATN（增广转移网络）分析器对句子做句法分析，然后每个动词都配有一组规则，规定该分析结果应如何映射到语义角色。这些规则主要参照语法功能（主语、宾语、特定介词的补语），但也会检查成分内部的特征，例如中心名词的生命度。后来的系统则从预先构建好的分析树上指派角色，同样依靠带有动词专属格框架的词典（Levin 1977；Marcus 1980）。

到 1977 年，格表示已被广泛使用并在人工智能和自然语言处理课程中讲授，在 Winston 1977 年的教材《人工智能》（Artificial Intelligence）第一版中，它被描述为自然语言处理的一项标准做法。

20 世纪 80 年代，Fillmore 提出了他的框架语义学模型，后来他这样描述其中的直觉：

> “框架语义学背后的想法是：说话人心中存在着可能相当复杂的情境类型，即一组组彼此关联的预期，它们有着各式各样的名称——框架、图式、场景、脚本、文化叙事、模因——而我们语言中的词语，正是以这样的框架作为预设背景来被理解的。”（Fillmore, 2012, 第 712 页）

“框架”这个词在当时似乎正弥漫于空气之中：大约同一时期，Minsky（1974）、Hymes（1974）和 Goffman（1974）都提出了一系列相关概念，还有以其他名称出现的相关概念，如脚本（scripts；Schank and Abelson, 1975）和图式（schemata；Bobrow and Norman, 1975）（比较可参见 Tannen, 1979）。Fillmore 还受到语义场理论家的影响，并在访问耶鲁大学人工智能实验室时注意到了 DeJong（1982）以及 Schank and Abelson（1977）等早期信息抽取系统所使用的槽—填充物清单。20 世纪 90 年代，Fillmore 借助这些洞见启动了 FrameNet 语料标注项目。

与此同时，Beth Levin 在她早期的格框架词典（Levin, 1977）基础上，写出了一本总结各类动词类别的著作，这些类别是按共有的论元实现方式定义的（Levin, 1993）。VerbNet 项目在这一工作之上继续推进（Kipper et al., 2000），此后不久便有了由 Martha Palmer 及其同事创建的 PropBank 语义角色标注语料库（Palmer et al., 2005）。

FrameNet 和 PropBank 所体现的丰富语言学标注与基于语料库的方法相结合，促成了语义角色自动标注方法的复兴，最初是在 FrameNet 上（Gildea and Jurafsky, 2000），随后是在 PropBank 数据上（Gildea and Palmer, 2002 等）。于是，这个在 20 世纪 70 年代最初用手写规则处理的问题，如今被普遍重新表述为一个由大规模、一致性良好的数据库所支撑的有监督机器学习问题。角色标注中许多常用的特征见于 Gildea and Jurafsky（2002）、Surdeanu et al.（2003）、Xue and Palmer（2004）、Pradhan et al.（2005）、Che et al.（2009）和 Zhao et al.（2009）。用依存分析而非成分分析的做法是在 CoNLL-2008 共享任务中引入的（Surdeanu et al., 2008）。综述可参见 Palmer et al.（2010）和 Màrquez et al.（2008）。

将神经方法用于语义角色标注的先驱是 Collobert et al.（2011），他们在卷积网络之上应用了一个 CRF。Foland, Jr. and Martin（2015）等早期工作着重于使用依存特征。后来的工作则完全弃用了句法特征：Zhou and Xu（2015b）引入了堆叠式（6–8 层）biLSTM 架构，He et al.（2017）则展示了如何用高速公路网络（highway networks）增强 biLSTM 架构，并用 A\* 解码取代 CRF，从而使 SRL 解码中能够施加各种各样的全局约束。

大多数语义角色标注方案都只在单个句子内部工作，关注的是动词性谓词（在 NomBank 中则是名词性谓词）的对象。然而在许多情况下，一个动词性或名词性谓词可能带有**隐含论元**（implicit argument）：它只出现在上下文的某个句子中，甚或根本没有出现、必须靠推断得到。在 This house has a new owner. The sale was finalized 10 days ago. 这两个句子中，第二句里的 sale 没有 ARG1，但一般读者会推断出这个 ARG1 应该是前一句提到的 house。寻找这类论元的任务称为隐含论元检测（implicit argument detection，有时简写为 iSRL），由 Gerber and Chai（2010）和 Ruppenhofer et al.（2010）提出。较新的神经模型参见 Do et al.（2017）。

为了避免对巨量标注训练集的需求，无监督的语义角色标注方法试图通过对论元聚类来归纳出语义角色集合。这一任务由 Riloff and Schmelzenbach（1998）和 Swier and Stevenson（2004）开创；另见 Grenager and Manning（2006）、Titov and Klementiev（2012）、Lang and Lapata（2014）、Woodsend and Lapata（2015）和 Titov and Khoddam（2014）。

框架标注方面近来的创新包括**内涵框架**（connotation frames），它标注关于谓词论元的更丰富的信息。内涵框架标出的是作者或读者对论元所持的情感——例如在 he survived a bombing 中使用动词 survive，就表达了作者对主语 he 的同情以及对 bombing 的负面情感。详见第 23 章。

选择偏好的研究远不止 Resnik（1993）和 Resnik（1996）的选择关联模型。相关方法包括聚类（Rooth et al., 1999）、判别式学习（Bergsma et al., 2008a）和主题模型（Ó Séaghdha 2010；Ritter et al. 2010），而约束既可以在词的层面表达，也可以在类的层面表达（Agirre and Martinez, 2001）。选择偏好也已被成功整合进语义角色标注之中（Erk 2007；Zapirain et al. 2013；Do et al. 2017）。
