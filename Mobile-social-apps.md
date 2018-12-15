## Social connections & interactions

### Wen-Yuan Zhu, Wen-Chih Peng, Ling-Jyh Chen, Kai Zheng, and Xiaofang Zhou. Modeling User Mobility for Location Promotion in Location-based Social Networks. Proc. fo ACM KDD, 2015.
  本文主要研究了位置推广问题（Location promotion problem in LBSN）中的关键技术。为了最大化定位推广的效益，将其形式化为LBSN中的影响最大化问题，在给定目标位置和LBSN的情况下，一组k用户（种子，能够成功传播并吸引大多数其他用户访问目标位置）。通过宣传概率（ propagation probability）来衡量，LBSN中的宣传概率不是静态不变的，需要考虑user mobility，需要对user mobility建模。\
**main contributions:**
1. 将Location promotion problem 形式化成图中的一个 influence maximization problem. 
2. 推导出了static propagation probability 通过 check-in records of users 和 social connections of users.
3. 考虑到target location和users’ check-in records，提出了2种模型：Gaussian-based mobility models和distance-based mobility models，来计算location-aware propagation probability 
4. 2种模型考虑了时空和社会特性.
5. 对两个真实数据集进行了全面的实验，结果表明所提出的模型适用于LBSNs的有效influence maximization.\
**Related work** introduce the influence maximization problem in social networks and the study of propagation probability.\
**Section 3 **define LBSN and Location promotion problem, also introduce the framework of Location promotion.\
**Section 4 **介绍了导出propagation probability in LBSNs的方法\
 **4.1**导出static propagation probability的方法\
 **4.2**导出location-aware propagation probability的方法\
   4.2.1 Gaussian-based mobility models\
     介绍了3种模型GMM-Basic, GMM-Spatial和GMM-Temporal，以及用前两种模型导出了propagation probability\
   4.2.2 distance-based mobility models\
     介绍了DMM-Basic模型，有两层，第一层是位置的静态分布，第二层是从访问地点移动到目标地点的概率密度，选择了柏拉图分布（Pareto distribution）。介绍了DMM-Social，并用其导出了propagation probability\
Section 5 experiences\
    2个数据集gowalla和brightkite。\
** 5.2 **比较了user mobility models，用log-likelihood衡量。DMMs比GMMs好，DMM-Social优于DMM-Basic。\
** 5.3 **不同距离分布的比较\
    DMM-Basic（Pareto distribution），DMM-Exponential（指数分布）和DMM-Lognormal（对数正态分布）。DMM-Basic更适合
** 5.4 **propagation probability的比较，用ROC曲线来表示。\
**Section 6 conclusion：**\
    总结 DMMs不仅考虑了签到记录的相关性，而且考虑了签到记录之间的关系，在捕获个人签到行为和处理签到数据的时空稀疏性问题方面，DMMs的表现优于其他最先进的方法，并且反映了LBSNs中不同目标位置的动态宣传概率。


