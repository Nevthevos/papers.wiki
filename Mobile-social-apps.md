## Social connections & interactions

### Wen-Yuan Zhu, Wen-Chih Peng, Ling-Jyh Chen, Kai Zheng, and Xiaofang Zhou. Modeling User Mobility for Location Promotion in Location-based Social Networks. Proc. fo ACM KDD, 2015.
> 本文主要研究了位置推广问题（Location promotion problem in LBSN）中的关键技术。为了最大化定位推广的效益，将其形式化为LBSN中的影响最大化问题，在给定目标位置和LBSN的情况下，一组k用户（种子，能够成功传播并吸引大多数其他用户访问目标位置）。通过宣传概率（ propagation probability）来衡量，LBSN中的宣传概率不是静态不变的，需要考虑user mobility，需要对user mobility建模。

> **main contributions:**
> 1. 将Location promotion problem 形式化成图中的一个 influence maximization problem. 
2. 推导出了static propagation probability 通过 check-in records of users 和 social connections of users.
3. 考虑到target location和users’ check-in records，提出了2种模型：Gaussian-based mobility models和distance-based mobility models，来计算location-aware propagation probability 
4. 2种模型考虑了时空和社会特性.
5. 对两个真实数据集进行了全面的实验，结果表明所提出的模型适用于LBSNs的有效influence maximization.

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

> **Key question：**how has this symbiotic relationship affected users’ social and ﬁnancial behavior？\
分析两个图：Venmo social graph（社交图，用户之间的朋友关系），Venmo transaction graph（交易图，用户之间的交易关系）

> **main contributions:**
> 1. 普通用户和企业之间都存在交易图，并且各自具有显著的特点
2. Venmo用户在交易图中形成异常密集的社区，使用k-core分解，结果发现Venmo交易社区与所有可用的用户交互数据集(Twitter retweets, Facebook messages)相似或更紧密。
3. 对社区属性分析得到结论，许多社区都是完全围绕单一交易类型(如租金等)进行交易的群体。其中一些群是暂时的，一旦特定的活动结束，用户就会休眠。这表明Venmo被许多人用作特定应用程序驱动的实用工具，而不是社会支付网络。\

从transaction & social graphs、users & communities、payment types & dynamics三个方面进行研究分析得出结论：\
Venmo的交易图提供了强烈的现实世界友谊的紧密表示，与传统在线社交网络的交互图相比，它具有更高的聚类效果和更高的互惠性。\
venmo交易存在于朋友和陌生人之间。这两种类型的交易显示了完全不同的图形属性，这些属性在分析整个交易时是隐藏的。\
可以通过集群和社区检测来识别不同的用户类别。

### Gang Wang, Bolun Wang, Tianyi Wang, Ana Nika, Haitao Zheng, Ben Y. Zhao. Whispers in the Dark: Analysis of an Anonymous Social Network. Proceedings of ACM SIGCOMM Internet Measurement Conference (IMC),2014.
>-本文是对匿名社交网络的分析，主要分析的app是Whisper，研究匿名性和缺乏社会联系性对用户行为的影响。\
Whisper network中的whisper指将用户文本的关键字放在一张背景图上，其他用户匿名地对其进行评论，用户账号不关联任何身份信息，也不会有浏览痕迹，用户之间可以私信交流，但不存在长期的联系关系。

> **main contributions:**
> 1. 在缺少social links的条件下，用户之间的互动更加随机，用户的communication patterns呈现出高度的分散性，低聚合性，communities的形成的主要原因是地理位置。“friends”的关系是短暂的，很少存在长期的友谊。另外，两个用户所在地区使用用户的数量越少，发布的whisper越多，他们联系到一起交互的可能性越大。(Section 4)
2. 对用户已有的行为特征进行分析，利用ML技术（RF分类器的结果最好），可以将用户分类为短期使用者和长期使用者(Section 5)
3. 分析了deleted whispers的内容（提取关键词）和特征以及删除时间。(Section 6)
4. 发现了一个攻击（写个简单的脚本就可实现）可以定位和跟踪whisper user，因为whisper发布时会将位置信息暴露给server，攻击者可以查询到相对距离。(Section 7)

### Chorley, Martin, Rossi, Luca, Tyson, Gareth and Williams, Matthew 2016. Pub crawling at scale: tapping Untappd to explore social drinking. Presented at: The 10th International AAAI Conference on Web and Social Media (ICWSM-16), Cologne, Germany, 18-20 May 2016. AAAI,
> 本文研究的app是untappd，untappd是一款用户可以在上面checkin自己的啤酒消费，可以与朋友分享和互动。

> **本文的研究工作主要有三部分：**
> 1. 研究用户的行为、饮酒习惯和与untappd的互动
2. 探索哪些种类的啤酒比较流行，用户对啤酒种类的偏好于文化的关系（主要分欧洲和美国）
3. 研究untappd的social graph和homophily

> **Key findings：**
> 1. Untapped规模大，4个月内有5百万的checkins，覆盖了40个城市
2. 大多数人控制了自己的饮酒量
3. 发现了不同的昼夜饮酒模式，揭示了工作日、周末和典型工作时间的不同趋势。文化趋势也可以通过城市中不同的时间模式提取出来(例如，巴黎的饮酒高峰在晚上9点左右，而伦敦是晚上7点左右)。
4. 我们观察到不同城市的人对特定类型的啤酒有明显的偏好。通过这种方法，可以根据签到将用户聚集到不同的地理区域。
5. 一个新生的Untappd社交网络已经存在，其友谊群组的规模中值为9。尽管数量稀少，但我们在社交网络中发现了明显的同质性，朋友们倾向于喝类似类型的饮料。


### Kanchana Thilakarathna, Suranga Seneviratne, Kamal Gupta, Mohamed Ali Kaafar, and Aruna Seneviratne. 2017. A deep dive into location-based communities in social discovery networks. Comput. Commun. 100, C (March 2017), 78-90.
> 本文是对LSBD(Location-based social discovery networks)的研究，LBSD中用户可以发现附近的好友并交流。LBSNs和LBSDs的主要区别是LBSD为研究physical location-based social links提供了机会，LBSNs主要是研究distant online social interactions. LBSDs有YikYak, Sweetr, Facebook的Near By Friends和Wechat的People Nearby（在2.1中提及）。本文主要研究的app是Momo。

> Momo有两个主要特点：一是discovery feature，Momo有典型的社交网络的功能（即时通信和状态更新），当用户使用Momo时，能发现一个附近使用者的列表，附近的人也能看到该用户的位置和状态。二是Momo可以创建基于位置的社区，同一社区的人必须至少一次去过同一个特定的location。

> 数据集分为两个，Updates和Communities datasets，Table 1是两个数据集的主要特征。Fig 1是在数据收集结束时期社区数量的全球分布图，Fig 2是每天社区数目增长的一个图。Fig 3a是每天社区生成的模式，每天晚9点到12点是peak，周六周日相对较少。Fig 3b是社区规模的PDF和CDF图，80%的社区规模小于20人（社区要扩大需要社区内成员频繁的联系）。
> **Section 3 描述Momo的社交结构，main contributions：**
> 1. 由于社区成员的限制和这个应用本身的社交发现功能，用户往往只加入到当地社区。所以与其他的社区网络相比Momo的社区数量少。而且，小城市用户的联系比大城市更紧密。
2. LBSD用户有规律地访问一组有限的位置，momo社区成员比不在社区中的用户要活跃。
3. 比较了2种选择方式，degree based和random based。Degree based在内容缓存的位置选择中表现较好，random based在内容缓存的用户选择中表现较好。Random selection 有助于发展privacy aware content delivery methods。
4. 前15%的位置或用户有高degree centrality能在3天内reach50%多的用户，为之后的内容分享和广告宣传提供参考
5. 位置排名很稳定，用户排名不稳定，用户有稳定的行为模式。
6. 在已经流行的位置形成新的社区的可能性高。

> **Section 4**描述用户mobility特点，基于位置的状态更新，working set是那些至少属于一个社区并且至少有一条状态更新的用户。观察到Spatial distance, diversity, co-location这些特征都可以用来区分community members和non-members。

> **Section 5**用上述特征来预测一个用户是否为community member。



