## Social connections & interactions

### Wen-Yuan Zhu, Wen-Chih Peng, Ling-Jyh Chen, Kai Zheng, and Xiaofang Zhou. Modeling User Mobility for Location Promotion in Location-based Social Networks. Proc. fo ACM KDD, 2015.
> 本文主要研究了位置推广问题（Location promotion problem in LBSN）中的关键技术。为了最大化定位推广的效益，将其形式化为LBSN中的影响最大化问题，在给定目标位置和LBSN的情况下，一组k用户（种子，能够成功传播并吸引大多数其他用户访问目标位置）。通过宣传概率（ propagation probability）来衡量，LBSN中的宣传概率不是静态不变的，需要考虑user mobility，需要对user mobility建模。

> **main contributions:**
> 1. 将Location promotion problem 形式化成图中的一个 influence maximization problem. 
> 2. 推导出了static propagation probability 通过 check-in records of users 和 social connections of users.
> 3. 考虑到target location和users’ check-in records，提出了2种模型：Gaussian-based mobility models和distance-based mobility models，来计算location-aware propagation probability 
> 4. 2种模型考虑了时空和社会特性.
> 5. 对两个真实数据集进行了全面的实验，结果表明所提出的模型适用于LBSNs的有效influence maximization.

> **Related work** introduce the influence maximization problem in social networks and the study of propagation probability.

> **Section 3**define LBSN and Location promotion problem, also introduce the framework of Location promotion.

> **Section 4**介绍了导出propagation probability in LBSNs的方法\
 **4.1**导出static propagation probability的方法\
 **4.2**导出location-aware propagation probability的方法\
   4.2.1 Gaussian-based mobility models\
     介绍了3种模型GMM-Basic, GMM-Spatial和GMM-Temporal，以及用前两种模型导出了propagation probability\
   4.2.2 distance-based mobility models\
     介绍了DMM-Basic模型，有两层，第一层是位置的静态分布，第二层是从访问地点移动到目标地点的概率密度，选择了柏拉图分布（Pareto distribution）。介绍了DMM-Social，并用其导出了propagation probability

> **Section 5 experiences**
    2个数据集gowalla和brightkite。\
**5.2**比较了user mobility models，用log-likelihood衡量。DMMs比GMMs好，DMM-Social优于DMM-Basic。\
**5.3**不同距离分布的比较\
    DMM-Basic（Pareto distribution），DMM-Exponential（指数分布）和DMM-Lognormal（对数正态分布）。DMM-Basic更适合
**5.4**propagation probability的比较，用ROC曲线来表示。

> **Section 6 conclusion:**\
    总结 DMMs不仅考虑了签到记录的相关性，而且考虑了签到记录之间的关系，在捕获个人签到行为和处理签到数据的时空稀疏性问题方面，DMMs的表现优于其他最先进的方法，并且反映了LBSNs中不同目标位置的动态宣传概率。

### Xinyi Zhang, Shiliang Tang, Yun Zhao, Gang Wang, Haitao Zheng, and Ben Y. Zhao. Cold Hard E-Cash: Friends and Vendors in the Venmo Digital Payments System. Proceedings of ICWSM, 2017
> 本文研究了社会关系在电子货币交易系统中的作用，分析了社会关系和金融交易之间的相互作用。研究的app是Venmo.

> **Key question:**
> how has this symbiotic relationship affected users’ social and ﬁnancial behavior？\
分析两个图：Venmo social graph（社交图，用户之间的朋友关系），Venmo transaction graph（交易图，用户之间的交易关系）

> **main contributions:**
> 1. 普通用户和企业之间都存在交易图，并且各自具有显著的特点
> 2. Venmo用户在交易图中形成异常密集的社区，使用k-core分解，结果发现Venmo交易社区与所有可用的用户交互数据集(Twitter retweets, Facebook messages)相似或更紧密。
> 3. 对社区属性分析得到结论，许多社区都是完全围绕单一交易类型(如租金等)进行交易的群体。其中一些群是暂时的，一旦特定的活动结束，用户就会休眠。这表明Venmo被许多人用作特定应用程序驱动的实用工具，而不是社会支付网络。

> 从transaction & social graphs、users & communities、payment types & dynamics三个方面进行研究分析得出**结论**：
> 1. Venmo的交易图提供了强烈的现实世界友谊的紧密表示，与传统在线社交网络的交互图相比，它具有更高的聚类效果和更高的互惠性。
> 2. venmo交易存在于朋友和陌生人之间。这两种类型的交易显示了完全不同的图形属性，这些属性在分析整个交易时是隐藏的。
> 3. 可以通过集群和社区检测来识别不同的用户类别。

### Gang Wang, Bolun Wang, Tianyi Wang, Ana Nika, Haitao Zheng, Ben Y. Zhao. Whispers in the Dark: Analysis of an Anonymous Social Network. Proceedings of ACM SIGCOMM Internet Measurement Conference (IMC),2014.
>-本文是对匿名社交网络的分析，主要分析的app是Whisper，研究匿名性和缺乏社会联系性对用户行为的影响。\
Whisper network中的whisper指将用户文本的关键字放在一张背景图上，其他用户匿名地对其进行评论，用户账号不关联任何身份信息，也不会有浏览痕迹，用户之间可以私信交流，但不存在长期的联系关系。

> **main contributions:**
> 1. 在缺少social links的条件下，用户之间的互动更加随机，用户的communication patterns呈现出高度的分散性，低聚合性，communities的形成的主要原因是地理位置。“friends”的关系是短暂的，很少存在长期的友谊。另外，两个用户所在地区使用用户的数量越少，发布的whisper越多，他们联系到一起交互的可能性越大。(Section 4)
> 2. 对用户已有的行为特征进行分析，利用ML技术（RF分类器的结果最好），可以将用户分类为短期使用者和长期使用者(Section 5)
> 3. 分析了deleted whispers的内容（提取关键词）和特征以及删除时间。(Section 6)
> 4. 发现了一个攻击（写个简单的脚本就可实现）可以定位和跟踪whisper user，因为whisper发布时会将位置信息暴露给server，攻击者可以查询到相对距离。(Section 7)

### Chorley, Martin, Rossi, Luca, Tyson, Gareth and Williams, Matthew 2016. Pub crawling at scale: tapping Untappd to explore social drinking. Presented at: The 10th International AAAI Conference on Web and Social Media (ICWSM-16), Cologne, Germany, 18-20 May 2016. AAAI,
> 本文研究的app是untappd，untappd是一款用户可以在上面checkin自己的啤酒消费，可以与朋友分享和互动。

> **本文的研究工作主要有三部分：**
> 1. 研究用户的行为、饮酒习惯和与untappd的互动
> 2. 探索哪些种类的啤酒比较流行，用户对啤酒种类的偏好于文化的关系（主要分欧洲和美国）
> 3. 研究untappd的social graph和homophily

> **Key findings：**
> 1. Untapped规模大，4个月内有5百万的checkins，覆盖了40个城市
> 2. 大多数人控制了自己的饮酒量
> 3. 发现了不同的昼夜饮酒模式，揭示了工作日、周末和典型工作时间的不同趋势。文化趋势也可以通过城市中不同的时间模式提取出来(例如，巴黎的饮酒高峰在晚上9点左右，而伦敦是晚上7点左右)。
> 4. 我们观察到不同城市的人对特定类型的啤酒有明显的偏好。通过这种方法，可以根据签到将用户聚集到不同的地理区域。
> 5. 一个新生的Untappd社交网络已经存在，其友谊群组的规模中值为9。尽管数量稀少，但我们在社交网络中发现了明显的同质性，朋友们倾向于喝类似类型的饮料。


### Kanchana Thilakarathna, Suranga Seneviratne, Kamal Gupta, Mohamed Ali Kaafar, and Aruna Seneviratne. 2017. A deep dive into location-based communities in social discovery networks. Comput. Commun. 100, C (March 2017), 78-90.
> 本文是对LSBD(Location-based social discovery networks)的研究，LBSD中用户可以发现附近的好友并交流。LBSNs和LBSDs的主要区别是LBSD为研究physical location-based social links提供了机会，LBSNs主要是研究distant online social interactions. LBSDs有YikYak, Sweetr, Facebook的Near By Friends和Wechat的People Nearby（在2.1中提及）。本文主要研究的app是Momo。

> Momo有两个主要特点：一是discovery feature，Momo有典型的社交网络的功能（即时通信和状态更新），当用户使用Momo时，能发现一个附近使用者的列表，附近的人也能看到该用户的位置和状态。二是Momo可以创建基于位置的社区，同一社区的人必须至少一次去过同一个特定的location。

> 数据集分为两个，Updates和Communities datasets，Table 1是两个数据集的主要特征。Fig 1是在数据收集结束时期社区数量的全球分布图，Fig 2是每天社区数目增长的一个图。Fig 3a是每天社区生成的模式，每天晚9点到12点是peak，周六周日相对较少。Fig 3b是社区规模的PDF和CDF图，80%的社区规模小于20人（社区要扩大需要社区内成员频繁的联系）。

> **Section 3 描述Momo的社交结构，main contributions：**
> 1. 由于社区成员的限制和这个应用本身的社交发现功能，用户往往只加入到当地社区。所以与其他的社区网络相比Momo的社区数量少。而且，小城市用户的联系比大城市更紧密。
> 2. LBSD用户有规律地访问一组有限的位置，momo社区成员比不在社区中的用户要活跃。
> 3. 比较了2种选择方式，degree based和random based。Degree based在内容缓存的位置选择中表现较好，random based在内容缓存的用户选择中表现较好。Random selection 有助于发展privacy aware content delivery methods。
> 4. 前15%的位置或用户有高degree centrality能在3天内reach50%多的用户，为之后的内容分享和广告宣传提供参考
> 5. 位置排名很稳定，用户排名不稳定，用户有稳定的行为模式。
> 6. 在已经流行的位置形成新的社区的可能性高。

> **Section 4**描述用户mobility特点，基于位置的状态更新，working set是那些至少属于一个社区并且至少有一条状态更新的用户。观察到Spatial distance, diversity, co-location这些特征都可以用来区分community members和non-members。

> **Section 5**用上述特征来预测一个用户是否为community member。


## Security and privacy
### {Li14} Muyuan Li, Haojin Zhu, Zhaoyu Gao, Si Chen, Le Yu, Shangqian Hu, and Kui Ren. All Your Location are Belong to Us: Breaking Mobile Social Networks for Automated User Location Tracking. Proc. of ACM MobiHoc, 2014.
> 本文针对LBSN apps的location privacy进行研究，发现现有的保护location privacy的技术并不能真正防止攻击。\
主要针对apps：wechat、Skout、Momo

> 本文研究的两个问题：
> 1. is it possible to make an involuntary localization of a random LBSN user by exploiting the public available information only?是否可能只利用公共信息对一个随机的LBSN user进行无意识的定位？
> 2. Secondly, could we freely track a particular user within a reasonably short time period?能否在一段短时间内定位到特定的用户？\
两个问题进研究的答案都是“yes”

> **Findings**：
> 1. An attacker could perform a range-free, involuntary user localization attack with high localization accuracy.
> 2. Furthermore, it can successfully establish very accurate user location proﬁle.

> **Contributions**：
> 1. 提出了attacks模型，可以攻击现有的LBSN apps
> 2. develop an automated user location tracking system and test it on leading LBSNs including Wechat, Skout, and Momo.
> 3. develop a framework that explores a grid reference system and location classiﬁcations to mitigate the attacks.

> **Section 2**主要介绍LBSNs可以分为两类：\
LBSNs with Exact Location Sharing 和LBSNs with Indirect Location Sharing. \
第一类还可以进一步分为Open Access Location Sharing和User Authorized Location Sharing. 第二类LBSNs使用了保护location privacy的技术，主要技术有：\
Relative Distance Only（只显示距离）\
Setting the Minimum Accuracy Limit（对定位精度进行限制）\
Setting the Localization Coverage Limits（定位覆盖的限制）\
对3个apps的定位精度进行了测试（Fig 1），发现即使采用了位置混淆技术，app中呈现的定位还是较准确地揭露了用户实际位置。

> **Section 3**介绍了攻击方法：
> Attacker满足的条件：
> 1. It only has the access right no more than a normal user of a given LBSN service
> 2. It is not allowed to hack the LBSN service by interfering its internal operations\
就是一个除了有权从普通服务用户那里获得的信息以外不能从LBSN服务中获得任何额外的信息的weak attacker。\
两种攻击者：A Casual Localization Attacker and a Determined Tracking Attacker.
> 针对三种保护location privacy的技术提出的三个确定用户定位的方法：
> 1. Iterative Trilateration based Localization Algorithm
> 2. Space Partition Attack based Localization Algorithm
> 3. a Social Popularity Index based approach

> **Section 4**介绍了这个automated user location tracking system的实现，有两个关键模块：the location spooﬁng module and the location reading module

> **Section 5**验证系统的实验部分，实验对象是3个apps，志愿者有30个，用了3周的位置追踪，测试范围包括United States, China and Japan，实验结果这个location tracking system的攻击可以获取用户的Top 5 locations（“Top N” locations refer to the locations that are most correlated to users’ identities）

> **Section 6**介绍了a user-centric privacy enhancement framework,为了平衡privact和utility，提出了a grid reference system and location classiﬁcations，实验结果表示a non-uniform grid reference system based on location classiﬁcation的效果更好。
> **Conclusion:**
> This paper targets 3 most popular LBSN apps and develop a novel automatic tracking system, real-world attack experiments show that the attack achieves high localization accuracy and the attacker can recover the users’ top 5 locations with high possibility.

### {Bilogrevic15} I. Bilogrevic, K. Huguenin, S. Mihaila, R. Shokri and J.-P. Hubaux, Predicting Users' Motivations behind Location Check-Ins and Utility Implications of Privacy Protection Mechanisms, Network and Distributed System Security (NDSS), 2015. "privacy and utility "
> 本文研究了用户在LBSN中location check-ins背后的动机和隐私保护机制对utility的影响。\
研究平台：Foursquare\
LBSN中常用的保护location privacy的方法是location obfuscation，包括semantic and geographical obfuscation。

> **Main contributions**：
> 1. present the ﬁrst methodology for inferring the motivations behind users’ location check-ins and their effect on users’ perceived utility loss that is caused by different levels of location obfuscation.
> 2. designs a utility loss function for designing usable location privacy protection mechanisms. 
> 3. study the trade-off between utility and privacy in Foursquare, based on the results of a survey of Foursquare users.
主要是提出了一个ML method来决定每个check-in背后的动机，设计了一个基于动机的predictive model来预测由location obfuscation造成的utility loss。\
Obfuscation等级分为四种Ls-Lg（low semantic obfuscation and low geographical obfuscation）, Hs-Lg, Ls-Hg, Hs-Hg。

> **Section 2**related work中介绍了已有的对用户分享位置信息的动机的研究，以及location obfuscation技术对utility的影响。

> **Section 3**详细介绍了数据收集调查和分析过程。参与者是利用MTurk平台有偿招募，满足4个标准。对参与者进行了online survey，survey的问题分成两部分。第一部分用来获取参与者大致的信息和位置分享习惯，并通过填写问卷的时间和目的分析筛选出了77个合格的参与者。第二部分来获取参与者check-ins的目的。总的purposes 分布（Fig 2）中，有63%是”Inform about activity”,”keep track of the places visited”,”appear cool”,”shared mood”. Utility用来表示用户location sharing后达到的效果是否符合自己sharing的目的。分析结果表明location obfuscation会造成utility loss，并且semantic obfuscation比geographical obfuscation造成utility loss更高。然后利用数据分析的结果构造了一个automated purpose-based utility model。

> **Section 4**首先利用check-ins的features，使用ML（实验结果证明RF效果最好）来推断purpose，purpose可以分为13种
第5部分基于这些purpose，semantic and geographical obfuscation来估计utility，实验结果证明非线性模型效果优于线性模型。对于privacy和utility的平衡，分析了四种混淆等级对utility的影响（Fig 7）。最后并提出了**limitations**：
> 1. 只是对check-in数据部分进行混淆，没有对用户发布的文本内容进行混淆
> 2. 采样样本只包含了US residents，针对的平台只有Foursquare
> 3. 数据集时间跨度为过去2年，不是最近的数据。


### {Polakis15} Iasonas Polakis, George Argyros, Theofilos Petsios, Suphannee Sivakorn, and Angelos D. Keromytis. Where's Wally?: Precise User Discovery Attacks in Location Proximity Services. Proc. of ACM CCS, 2015. "User location discovery

### {Wang16} Gang Wang, Sarita Y. Schoenebeck, Haitao Zheng, Ben Y. Zhao. "Will Check-in for Badges": Understanding Bias and Misbehavior on Location-based Social Networks. Proc. of AAAI ICWSM, 2016.
> Check-in traces用来研究human movement，但是最近的工作指出，用户的checkin data和实际的mobility存在差异。所以本篇论文意在验证用户实际的mobility和check-in数据的差异并研究错误check-in背后的动机。\
研究的对象：the original Foursquare app（而不是 Swarm app），主要数据集来自（Zhang and others 2013）的工作，扩展数据集从Mturk平台众包得到。
> **Key questions:**
> 1. misrepresentation of user locations普遍吗？self-selection bias对先前实验结果的影响。
> 2. 导致用户发布错误的checkin背后的动机是什么
> 3. Foursquare可以采取什么措施来限制这种现象，然后用户的参与度会有什么影响

> **本文的工作主要分为两部分**：
> 1. 对Foursquare的用户进行了一个众包调查（相当于a broader study），关注于他们的checkin behavior和可能的实际location的misrepresentation，并让他们解释背后的动机
> 2.从早期工作（Zhang and others 2013）对Foursquare的研究获取测量数据集来统计研究misrepresented checkins，并研究self-selection bias对false checkin 所占比例的影响。

> **Conclusions:**
> 1. 众包得到的数据集中misrepresented checkins相对于早期工作（Zhang and others 2013）中数据集中的少
> 2. 两种数据集中misrepresented checkins都存在且占了很大比例
> 3. Missing checkins主要是由于个人原因，extraneous checkins主要是由于Foursquare提供的额外的奖励
> 4. extraneous checkins可以通过改变激励机制来减少，但是会降低用户的参与度

> **我们的工作分为三步**：
> 1. 使用数据集（Zhang and others 2013）来描述Foursquare的missing and extraneous checkins。量化checkin traces与用户实际的mobility patterns，并推断可能的原因。
> 2. 对Foursquare用户进行了一项调查以更深入地了解他们misrepresented checkins背后的动机。确定并验证了5个关键的假设。
> 3. 讨论了所得的发现对Foursquare和human mobility研究的更广泛的影响。\
checkins可以分为honest checkin, extraneous checkins(75% of total checkins, 其中73%是由于额外的奖励造成的), missing checkins(89% of all visits)

> **提出了5个假设**：\
H1：The self-selected dataset is biased towards highly active users.\
H2：Self-selection bias can lead to underestimates of missing check-ins and overestimates of extraneous check-ins.\
H3：Users who neglect to perform check-ins do so either because they simply forget, or because they actively avoid checking-in for personal reasons.\
H4：Extraneous check-ins are primarily motivated by the reward mechanisms in Foursquare.\
H5：Removing the reward mechanisms from Foursquare would hurt the user engagement of Foursquare.\
对用户进行问卷调查，12个问题，证实了上述5个假设。

> **Limitations**：
> 1. 从Mturk平台上招募志愿者不可避免地引入了sampling biases
> 2.基于最初了Foursquare app进行研究，而不是 Swarm app


### {Li17} Huayi Li, Geli Fei, Shuai Wang, Bing Liu, Weixiang Shao, Arjun Mukherjee and Jidong Shao. Bimodal Distribution and Co-Bursting in Review Spam Detection. Proc. of WWW, 2017. propose a co-bursting network based on co-bursting relations, which helps detect groups of spammers more effectively than existing approaches
> 本文主要研究了网络中评论者在一定时间内发布评论数量（即reviewers’ posting rates）的分布，提出了一个CHMM模型来检测垃圾评论和垃圾评论者群体，进一步提出了一个co-bursting network.本文基于的数据集是大众点评中的评论，实际实验中数据集包含了1582069 reviews from 67698 reviewers，大众点评自己的垃圾评论过滤器已经将每个评论label为spam和non-spam。
> **main contributions**：
> 1. 发现spammers和non-spammers的posting rate分布和state transition分布呈现不同的双峰分布（bimodal distribution，Fig 2中），提出了一个two mode LHMM model 来检测这个双峰分布。
> 2. 基于LHMM提出了co-bursting的概念，并将LHMM扩展成CHMM来检测co-bursting signal，利用reviewer posting patterns和co-bursting behaviors。
> 3. 利用模型的隐藏状态来构建了一个co-bursting network，确认了spammer群体，比基于co-reviewing的工作更有效果。\
co-bursting就是spammers在一段短时间内集体性地积极地给几家商家写评论。（Fig 1）

> **Section 3**model reviewers’ activities\
文中一开始用the Poisson Process来model reviewers’ posting behaviors，呈双峰（Fig 2），但是一般情况下the Poisson Process建模出来的结果应该是单峰，所以改用了一个two mode LHMM model验证了双峰分布的合理性，原因是non-spammers一般会在吃过某家餐厅后总结一下进行评论，spammers在一次fake评论活动结束后不太会写评论。\
Fig 2得到的结论：两个峰值的中心相距远，表明两种不同的模式。active mode可能是spammers合谋进行的具有侵略性的结果。non-spammers在一段时间之后写了一些评论来总结他们最近的经验时，很可能会出现active mode。x轴是对数，所以non-spammers的评论直方图的尾部比spammers长，说明non-spammers的评论大多在inactive mode时写的。spammers的评论在active mode时多。non-spammers的评论的平均时间间隔大约是spammers的2到3倍。\
Fig 3得到的结论：即使不同的spammers在active mode下有不同的posting rates，单个spammer的posting rates不会有太大变化。但是不同时间戳下平台用户的posting rates可能不同。当spammers有活动时，他们开始以不同的速率发布假评论，来自不同活动的spammers的行为不同。\
基于2类评论者emission probability and transition probability的不同，提出了Labeled Hidden Markov Model (LHMM)。\
Co-review和co-spamming不同。3.4中提出了6个指标来量化co-spamming，研究co-bursting的行为，根据co-bursting signals提出了Coupled Hidden Markov Model (CHMM)。以及一个算法来构造co-bursting network，检测出spammers groups。


## Spatial-temporal analysis / UGC analysis

### {Preoţiuc-Pietro13} Daniel Preoţiuc-Pietro, Trevor Cohn. Mining User Behaviours: A Study of Check-in Patterns in Location Based Social Networks. Proc. of ACM WebSci, 2013.

### {Silva14} Thiago H Silva, Pedro O. S. Vaz de Melo, Jussara M. Almeida, Juliana Salles, Antonio A. F. Loureiro. Revealing the City that We Cannot See. ACM Transactions on Internet Technology (TOIT). 2014, 14(4), Article 26.
> 本文的目的在于研究可以怎样利用participatory sensor networks来更好地理解不同城市的human dynamics。\
使用的数据集来自Foursquare（4672841 checkins, 1929237 different venues, during one week of April 2012）

> **Main contributions**：
> 1. propose the City Image visualization technique based on transition graphs to show cities’ features
> 2. use the City Image technique to identify similarities and differences of human dynamics; propose a methodology to cluster cities according to the routines of their citizens.
> 3. Use centrality metrics to complement the City Image technique

> **Section 4** 考虑了Foursquare PSN 的主要特点：\
Fig 2显示了不同类别的venues中的checkin数量分布，Fig 3表明the number checkins shared by each user 的分布是重尾分布。主要选择了Table 2中的30个城市进行分析。从这之中选择了8个城市进行网络空间覆盖率的分析（Fig 5），影响network spatial coverage的因素有经济水平、人口密度、文化差异等。感知数据与时间和星期有关（Fig 6）。

> **Section 5** 介绍了the City Image visualization technique based on transition graphs，the City Image is a square matrix that displays a visualization of a city dynamics based on the frequency of transitions that are performed by its inhabitants. transition的要求是：必须有同一个人连续的checkin，checkin必须发生在不同地点，同一天发生（相邻天不超过4小时），对4个时间段（weekday/weekend during the day (from 5:00 am to 6:00 pm), and weekday/weekend during the night (from 6:01 pm to 4:59 am).）分析，建立square matrix。Limitations: 天气因素、数据集只反映了一小部分人（Foursquare中checkin活跃的用户）、数据集只包含了一周时间太短（又展开了一周的数据收集，两周数据分析结果差不多）

> **Section 6** 表明how the City Image technique can be used for a quantitative comparison of different cities，对不同的城市进行了聚类。

> **Section 7** 通过网络中心度度量的三个指标：degree centrality、closeness centrality 、betweenness centrality来完善城市可视化。

> 最后总结并提出了工作展望，the City Image technique的应用有推荐系统、检测城市的动态性、针对出租车司机的客人推荐系统。



### {Yang15} Dingqi Yang, Daqing Zhang, Vincent W. Zheng, Zhiyong Yu. Modeling User Activity Preference by Leveraging User Spatial Temporal Characteristics in LBSNs. IEEE Trans. on Systems, Man, and Cybernetics: Systems (TSMC), 45(1): 129-142, 2015


### {Noulas15} Anastasios Noulas, Blake Shaw, Renaud Lambiotte, Cecilia Mascolo.  Topological Properties and Temporal Dynamics of Place Networks in Urban Environments. In Proceedings of 24th International World Wide Web Conference (WWW2015). Industrial Track. Florence, Italy. May 2015.
> 本文提出利用mobile user trajectory来建立spatial network不足够来构建真正的place network in urbans，提出除了空间特征，还需要考虑网络的拓扑性质和时间动态性。本文的工作分三步：第一步是分析place network growth和时间动态性的pattern，第二步是分析place network的拓扑性质，第三步建立一个新的gravity model（DynamicGravity）来预测未来的place network。\
利用的数据集是Foursquare（a LBSN）的longitudinal dataset。

> **Place network growth and temporal pattern analysis（section 2）**：\
Network pattern——有向图G：节点代表城市，边代表一个用户直接从城市i到城市j，transition发生次数代表权值。Egde的数量超线性增长与node的数量（Fig 2）\
Temporal dynamics——随着时间network中新增place概率减少（Fig 3），新边出现的概率比较平稳（Fig 4），边的寿命减少（Fig 5），边存在的概率与边的权值关系密切（Fig 6），新节点出现的概率平稳基本很少（Fig 7），节点的寿命逐渐减少（Fig 8）。\
Place network与social network不同在于links是短暂的，同时说明在考虑预测model的时候要考虑时间动态性。

> **Topological properties of place networks（section 3）**：\
考虑network heterogeneity，节点的度Place network与social network一样呈重尾分布（Fig 9），Fig 11表明了城市的基本要求：食物和交通。考虑triadic closure和small-world property，Place network与social network也相似，也是small-world。同时Place network类似于web graph，从assortativity来看。

> **A new gravity model for link prediction In place networks（section 4）**：\
需要考虑三个因素：network-level interactions, human mobility dynamics, geographic distance
定义了多个predictor，研究link prediction问题。利用引力模型来重现human mobility dynamics，比较了静态和动态的gravity model（DynamicGravity），以及监督学习来确保预测准确率。

> 实验部分利用AUC和ROC作为指标来评估预测效果，DynamicGravity最优。
