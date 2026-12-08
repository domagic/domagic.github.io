---
title: "Bias and debias in recommender system: A survey and future directions"
slug: bias-and-debias
type: academic
tags: [bias|偏差, debias|去偏, recommender-system|推荐系统, feedback-loop|反馈循环, paper-notes|论文笔记]
date: 2026-12-08T14:33:57.000Z
visibility: public
status: published
summary: Chen 等系统梳理推荐系统中的七类偏差，沿采集—学习—分发—反馈循环说明选择、曝光、从众、位置、归纳、流行度偏差与不公平的产生机制，比较倾向得分、插补、双重稳健估计与点击模型等去偏方法，并讨论偏差放大、多轮反馈与直播场景下的评估设计。
authors: [Jiawei Chen, Hande Dong, Xiang Wang, Fuli Feng, Meng Wang, Xiangnan He]
venue: ACM Transactions on Information Systems
year: 2023
---

# Bias and debias in recommender system: A survey and future directions

**表 1　论文基本信息**

<table style="border-collapse:collapse;border:0;border-top:2px solid currentColor;border-bottom:2px solid currentColor">
<thead>
<tr><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">项目</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">内容</th></tr>
</thead>
<tbody>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">原题</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Bias and debias in recommender system: A survey and future directions</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">作者</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Jiawei Chen, Hande Dong, Xiang Wang, Fuli Feng, Meng Wang, Xiangnan He</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">发表</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">ACM Transactions on Information Systems, 41(3), Article 67 (February 2023)</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">CCS Concepts</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Information systems → Recommender systems</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">DOI</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em"><a href="https://doi.org/10.1145/3564284">10.1145/3564284</a></td></tr>
</tbody>
</table>

![图 1　ACM 出版版论文首页](assets/2023-TOIS-Bias-and-debias/figure-01.png)

**图 1　ACM 出版版论文首页**

## 一、研究现象：进房记录是怎样产生的？

用户在推荐页点进一间直播间，平台便记录了一次进房。如果一间直播间没有留下进房记录，原因可能各不相同。它可能还未开播，可能已经开播但没有被推荐，也可能显示在页面较下方，用户滑走前没有看到。即便用户确实看到了直播卡片，是否进房也可能受到卡片位置、观看人数或主播熟悉度的影响。只看进房日志，这些情况都会表现为同一个结果。

这给推荐学习带来两个连续的问题。第一，用户能接触哪些直播间，已经受现有系统控制。模型从日志学习时，头部主播通常有更多机会积累正反馈，新开播的房间则要在信息更少的情况下参与排序。第二，新模型决定下一轮展示，进一步影响接下来能收集到哪些反馈。若一间房因前期展示较多而拥有更多进房记录，系统又据此提高其排序，早期的机会差异就可能延续到多轮推荐。

这篇综述把上述现象放入**推荐反馈循环（Recommendation Feedback Loop）**。它考察数据由谁、在什么条件下产生，模型怎样把这些观察转化为排序，以及排序如何改变用户和内容提供者下一轮获得的机会。直播只是其中一个应用场景。同样的逻辑也适用于商品、影视和信息流推荐。

## 二、研究问题与科学问题

**研究问题。** 推荐系统（Recommender System）的偏差在哪里产生、以什么机制传导？在既定研究目标和数据条件下，应当选择哪一类去偏方法（Debiasing Method）？

第一层科学问题是**观测与目标之间的差异**。若研究者希望估计用户在接触某个内容时的反应，历史日志只记录了旧策略选中的内容及部分用户行为。即使在日志上预测得很准，模型对未充分展示的内容、其他位置或新策略的表现仍有待确认。去偏首先要明确目标量（Estimand），例如是预测现有页面中的进房，还是估计在相同展示条件下不同直播间的进房概率。这两个目标所需的数据和识别条件不同。

第二层是**反馈如何形成**。有些机制改变的是某条反馈能否被记录，例如用户是否看到了推荐卡片。有些机制改变的是用户实际给出的反馈，例如看到较多在线观众后，用户提高了对房间热度的判断。前者可以从观测概率入手，后者需要解释外部信号如何改变用户反应。排序位置同时可能作用于这两个环节。

第三层是**推荐结果如何影响下一轮系统**。推荐的准确率、不同主播的展示机会以及用户长期看到的内容分布，是不同的研究对象。即便某轮去偏改善了离线预测，也要经过后续观察才能判断，它是否改变新主播获得反馈的机会，以及这种变化能否持续。

## 三、作者的分析框架

这是一篇覆盖 180 余篇研究的文献综述（Literature Survey）。作者先在推荐、检索和数据挖掘等领域的主要期刊与会议中检索 2010 至 2021 年的相关研究，再沿论文的引文关系扩展文献范围。他们按照推荐反馈循环组织已有工作，并通过统计分布、因果图（Causal Graph）及代表性方法说明不同偏差的产生机制。论文的主要产出是偏差分类和方法框架。各方法的证据来自其对应研究，应用时需要结合具体的反馈类型和识别假设。

![图 2　推荐反馈循环及各环节的偏差](assets/2023-TOIS-Bias-and-debias/figure-02.png)

**图 2　推荐反馈循环及各环节的偏差**

图 2 左侧从用户开始，沿箭头阅读。首先，用户浏览、点击或评分，系统在**采集（Collection）**阶段将行为写入日志。其次，算法用日志进行**学习（Learning）**，将历史行为概括成对用户与内容的预测。最后，系统在**分发（Serving）**阶段提供前 $N$ 项推荐（Top-N Recommendation）。用户对这批结果的反应，又成为下一轮日志。

右侧把偏差放回对应的位置。选择、曝光、从众和位置偏差主要发生在反馈形成与采集过程中。归纳偏置是学习阶段引入的模型假设。流行度偏差和不公平体现在推荐结果中。图中央的偏差放大（Bias Amplification）跨越三个阶段。它描述的是现有偏差如何随多轮推荐积累。

**表 2　推荐系统的七类偏差及对应的分析入口**

<table style="border-collapse:collapse;border:0;border-top:2px solid currentColor;border-bottom:2px solid currentColor">
<thead>
<tr><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">环节</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">类型</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">产生机制与分析入口</th></tr>
</thead>
<tbody>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户 → 数据</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">选择偏差（Selection Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户自主选择给哪些项目评分。若评分意愿依赖评分本身，已提交的评分会偏离目标总体。可以考察缺失机制、估计评分被记录的概率，或对缺失部分插补。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户 → 数据</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">曝光偏差（Exposure Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户只能接触到部分项目。未发生点击可能源于未曝光，也可能源于曝光后缺乏兴趣。可以使用曝光日志，或显式建模曝光机制。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户 → 数据</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">从众偏差（Conformity Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">公开评分、评论或热度影响用户的判断。可以借助社会信号的变化，区分用户原有偏好与社会影响。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">用户 → 数据</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">位置偏差（Position Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">靠前位置既可能增加被查看的机会，也可能因用户信任排序而提高点击意愿。可以通过位置变化估计展示效应，或对查看与信任分别建模。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">数据 → 模型</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">归纳偏置（Inductive Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">模型用结构或学习规则约束如何从历史推广到未知实例。应当结合任务判断这一约束何时有利于泛化，以及对哪些预测有影响。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">模型 → 用户</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">流行度偏差（Popularity Bias）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">与给定参照相比，系统对热门内容给予过多推荐机会。可以比较不同流行度区间的曝光份额，并在排序目标中控制热门内容的集中程度。</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">模型 → 用户</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">不公平（Unfairness）</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">推荐在对待用户群体、内容提供者或个体时出现系统性差异。应先明确受影响的对象、公平准则及比较条件，再选择数据重加权、正则化等方法。</td></tr>
</tbody>
</table>

## 四、快速阅读：怎样把偏差机制与去偏方法对应起来

### 4.1 日志只覆盖部分用户与内容时，先解释缺失是如何产生的

选择偏差和曝光偏差都使日志覆盖不完整，但两者的分析起点不同。在显式反馈（Explicit Feedback）中，用户可能只在很满意或很不满意时主动评分。若要估计所有用户对看过内容的平均评分，直接计算已提交评分的平均值，容易高估极端评价的比重。综述援引了 Marlin 等人（2007）的评分研究。研究者请用户给随机选中的歌曲评分，再与用户自选歌曲的评分比较，发现主动评分更偏向喜欢的歌曲，特别好或特别差的歌曲也更容易被评价。在隐式反馈（Implicit Feedback）中，进入房间、关注或观看时长都是使用行为。某人对某间房没有进房记录，连候选卡片是否到达过他面前都可能未知。

倾向得分（Propensity Score）方法着眼于哪些反馈更容易出现。若一条反馈被记录的概率较低，它在分析中承担较大的权重。插补（Imputation）方法则用模型估计缺失部分的反馈或预测误差。双重稳健估计（Doubly Robust Estimation）把两种信息结合起来，用观测数据校正插补值。选择哪一种方法，取决于现有日志是否能够支持观测概率的估计，以及对未观测部分的预测能否成立。

### 4.2 展示环境改变用户行为时，需要分解影响路径

从众偏差关注其他人的行为如何影响用户反应。以实时在线人数为例，它可能传递内容质量的信息，也可能让用户倾向于进入人多的房间。若目标是估计同一房间在不同热度显示条件下的进房变化，需要比较可比用户在不同显示条件下的反应。仅以平台现有的在线人数解释点击，往往会同时混合房间质量、排序策略和用户反应。

位置偏差也至少包含两条路径。排在首屏的房间更容易被看见，这是查看机会的差异。用户看见卡片之后，可能因为它排在前面而认为平台更认可它，这是信任偏差（Trust Bias）。位置交换可以帮助估计排序对行为的总体影响。若要进一步分解两条路径，还需要额外的查看信息或可检验的点击模型（Click Model）。

### 4.3 模型及其输出需要按研究目标评估

归纳偏置决定模型怎样推广已学到的规律。例如，矩阵分解（Matrix Factorization）用较少的潜在维度表示用户和项目，并用向量内积预测匹配程度。这类结构让模型在数据稀疏时仍能做出预测。评估时可以进一步追问，模型的结构、采样规则或优化目标，使哪些项目特征更容易在排序中发挥作用。

流行度偏差需要参照。热门主播的内容可能确实更符合部分观众的偏好。研究者可以先定义参照分布，例如各用户历史上的流行度偏好，或在相近相关性与开播条件下不同主播的展示份额，再判断热门项目是否被过度推荐。相应方法包括在排序损失中加入正则化（Regularization）、用对抗学习（Adversarial Learning）约束表示，或用因果建模（Causal Modeling）分解流行度与用户兴趣对行为的影响。

公平性的对象可以是用户，也可以是内容提供者。用户侧公平（User-side Fairness）可关注不同群体获得相关结果的机会。提供者侧公平（Provider-side Fairness）可关注条件相近的主播能否获得相当的可见度。对于这一问题，模型重加权或排序约束改变的是机会如何分配，评价指标也应直接反映这一目标。

## 五、核心结论与直播研究中的应用

### 5.1 综述得出的认识

**推荐数据由用户行为和平台策略共同生成。** 历史日志能够支撑的推断范围，取决于系统曾经展示过什么、用户如何注意到它，以及何时留下反馈。研究者只有先定义目标人群、候选集合和展示条件，才能解释离线结果代表怎样的表现。

**不同偏差具有不同的生成机制，也可能由同一次行为共同体现。** 一条来自榜首直播间的进房记录可能同时反映较高的曝光机会、对排序的信任和对房间热度的反应。对一项机制的校正，所回答的是该机制对应的问题。多重偏差并存时，需要说明模型校正了哪些路径，以及其他路径如何进入解释。

**偏差会随系统更新而变化。** 作者把动态偏差（Dynamic Bias）、多重偏差的联合处理和更可靠的去偏评估列为后续方向，同时讨论倾向得分估计的偏差与方差权衡、用辅助知识减少信息稀疏、通过因果图表达机制、区分有益与有害的偏置，以及准确性与公平性的权衡。这些方向都要求研究者先定义希望保留、减少或比较的差异，再选取能反映这一目标的证据。

### 5.2 以 KuaiLive-M3 的进房预测为例

用 [KuaiLive-M3 数据集](2026-KuaiLive-M3-dataset-report.md) 研究进房时，可以把观测单位定义为**某用户在某一时刻面临的一场直播**。先用房间元数据 `live_room_meta.parquet` 中的开播与结束时间界定样本内当时在线的房间，再将互动文件与曝光文件 `live_show.parquet` 按用户、场次与时间对齐，区分已进房、记录为曝光后未进房、缺少曝光记录三种情况。若研究预测时点的实时推荐，结束时间适合在事后重建历史在线区间，模型输入仍应限于该时点能够取得的信息。

这一区分改变了离线实验的含义。对记录为曝光后未进房的样本，标签可用于分析给定日志展示条件下的进房行为。对缺少曝光记录的在线房间，参与进房预测排序前，需要明确抽样规则和目标候选分布。把两类样本合并当作同一种负反馈，会把旧策略更常展示哪些房间混入用户兴趣的估计。数据文件中的曝光事件也应按其日志定义解读。若缺少列表位置、真实查看或已知分发概率，就需要额外数据才能估计位置效应，或用逆倾向加权评估新策略。

针对流行度，可以用预测时点之前的观众数或主播历史进房量定义热度，分组比较推荐与实际展示结果。以直播场次（Live Session）为单位，关注的是当场内容获得多大可见度。以主播为单位，则关注展示机会是否长期集中于少数提供者。同一主播多次开播时，这两种分析得出的结论可以不同。以上应用是从综述框架推导的研究设计思路。

## 六、进阶精读：因果路径、估计量与反馈循环

### 6.1 从因果图读出四种数据偏差

![图 3　四种数据偏差的因果图](assets/2023-TOIS-Bias-and-debias/figure-03.png)

**图 3　四种数据偏差的因果图**

图中 $U$ 为用户，$I$ 为项目，$R$ 为反馈标签，$S$ 为观测指示变量。$S=1$ 表示该标签被记录。$E$ 为曝光，$P$ 为公众意见，$Q$ 为项目位置。四幅图都保留了用户和项目对反馈标签的直接影响。蓝色路径显示各类偏差分别经过什么机制作用于反馈或观测。

1. **选择偏差｜图 3(a)。** $R\to S$ 表示用户可能根据自己的反应决定是否提交评分。$U\to S$ 与 $I\to S$ 则表示不同用户、不同项目的评分概率也可能有差异。以评分为例，若潜在评分在给定用户与项目信息后仍影响评分是否缺失，就构成非随机缺失（Missing Not at Random, MNAR）。因果图把 $S$ 表示为反馈与用户、项目特征的共同结果。只分析 $S=1$ 的样本，会额外引入由共同选择造成的关联。从已评分样本外推到更广的目标总体，需要进一步刻画这种选择机制。
2. **曝光偏差｜图 3(b)。** $U$ 和 $I$ 影响 $E$，$E$ 与 $R$ 共同指向 $S$。在图所概括的隐式反馈环境中，产生可记录的正向互动既要存在接触机会，也取决于用户反应。若用户没有被推荐到该项目，日志无法揭示其在曝光条件下是否会互动。
3. **从众偏差｜图 3(c)。** $U$ 和 $I$ 除了直接影响 $R$，也可经由公众意见 $P$ 影响 $R$。例如，由于社区关系或内容类型不同，用户接触到的评价可能不同。即使研究者能收集每位用户的反馈，反馈本身仍可能包含社会影响。若目标是预测当前界面中的反应，公众意见可以是相关预测信息。若目标是估计不显示公众意见时的反应，需明确相应的干预条件。
4. **位置偏差｜图 3(d)。** 位置 $Q$ 同时经过 $Q\to E\to S$ 和 $Q\to R\to S$ 作用于观测。前一条对应前排内容更容易被查看，后一条对应用户看到内容后，仍可能因为其所在位置而改变判断。旧策略又会根据用户和项目分配位置。直接比较首位与末位的点击率时，位置效应因而与策略原有的相关性判断混在一起。

### 6.2 风险估计与逆倾向得分

设模型 $f_\theta$ 根据用户 $U$ 和项目 $I$ 预测反馈。损失函数 $\ell$ 衡量预测与反馈 $R$ 的差距。以目标分布 $p_E$ 为准，目标风险（Target Risk）写为

$$
L_E(\theta)
=
\mathbb{E}_{(U,I,R)\sim p_E}
\big[\ell(f_\theta(U,I),R)\big].
\tag{1}
$$

实际训练按历史观测分布 $p_T$ 取样。即使用同一个损失函数，两个分布赋予不同用户、项目和反馈的权重也可能不同。综述用用户与项目等权的评分评估解释这种差异。对于直播，谁在何时具备接收推荐的条件，以及哪些房间当时在线，应进入目标集合的定义。

以给定目标集合中 $N$ 个等权用户－项目对为例，令 $\ell_j$ 为第 $j$ 对在固定模型下的损失，$S_j$ 表示能否观测到该损失，$\pi_j=\Pr(S_j=1)$ 是其观测倾向。逆倾向得分估计（Inverse Propensity Scoring, IPS）为

$$
\widehat L_{\mathrm{IPS}}
=
\frac{1}{N}\sum_{j=1}^{N}
\frac{S_j\ell_j}{\pi_j}.
\tag{2}
$$

当 $S_j=0$ 时，该项贡献为零，计算时无需知道其损失。若每项 $\pi_j>0$ 且使用的观测概率正确，观测过程只决定能否看到既定损失，则有 $\mathbb E[S_j\ell_j/\pi_j]=\ell_j$。例如，两组等规模样本的记录概率分别为 $0.8$ 与 $0.2$，平均每 100 对会分别留下约 80 条和 20 条记录。按 $1.25$ 和 $5$ 加权后，两组记录的权重总和在期望上都是 100，恢复了目标中的等权比例。

这也解释了估计的边界。记录概率为零时，数据缺乏对应支持（Support）。概率很低时，少数样本权重很大，估计方差会升高。截断权重（Weight Clipping）限制最大权重，可以降低方差，也会改变被截断样本的期望贡献。估计新排序策略的效果时，另一个常见权重是目标策略与日志策略对同一动作的概率之比。这里的“动作”是被选来展示的项目或列表，需要按研究单位界定。这个比值和式（2）中某条损失能被记录的概率对应不同的估计任务。

### 6.3 双重稳健估计如何校正插补误差

以 Wang 等人（2019）的评分预测误差估计为例，令 $\widehat\ell_j$ 为插补模型对第 $j$ 个预测误差给出的估计，$\widehat\pi_j$ 为估计的观测倾向。双重稳健估计量可写为

$$
\widehat L_{\mathrm{DR}}
=
\frac{1}{N}\sum_{j=1}^{N}
\left[
\widehat\ell_j+
\frac{S_j}{\widehat\pi_j}
\left(\ell_j-\widehat\ell_j\right)
\right].
\tag{3}
$$

方括号里的第一项给所有目标对象提供一个初始估计。第二项只用已观测对象计算，它把“实际误差减去插补误差”的残差加权补回。比如，某组房间的进房预测误差被插补模型系统性低估。真实反馈被观测到时，这组样本上的正残差会把平均误差向上校正。式（3）插补的是预测误差，允许其与预测评分使用不同的模型。

把估计出的辅助量视为固定，对同一项的观测过程取期望，其相对真实误差的偏差为

$$
\mathbb E\!\left[
\widehat\ell_j+
\frac{S_j}{\widehat\pi_j}
(\ell_j-\widehat\ell_j)
\right]-\ell_j
=
\left(1-\frac{\pi_j}{\widehat\pi_j}\right)
(\widehat\ell_j-\ell_j).
\tag{4}
$$

只要此处的倾向正确，或插补误差等于真实预测误差，对应的乘积就为零。若两项都估得不准，剩余偏差取决于它们如何共同变化。实践中，能否估得可靠的辅助量仍取决于可观测信息、样本覆盖与模型设定。尤其当缺失取决于未观测反馈时，双重稳健这一性质本身并不能从日志中识别缺失机制。

### 6.4 用点击模型解释位置效应

基于位置的模型（Position-Based Model, PBM）用两个事件描述点击。设 $C=1$ 表示点击，$A=1$ 表示用户实际查看了条目，$q$ 是条目位置。若点击以查看为前提，查看概率只由位置决定，并且在给定用户和项目后位置不再影响查看后的点击概率，则有

$$
\Pr(C=1\mid u,i,q)
=
\Pr(A=1\mid q)\,
\Pr(C=1\mid u,i,A=1).
\tag{5}
$$

第一项表示位置带来的查看机会。例如，某位置的查看概率是 $0.5$，查看后点击的概率为 $0.4$，则该位置的总体点击率为 $0.2$。第二项反映用户查看条目后的点击倾向。若用户在看见后仍信任靠前的内容，第二项也随 $q$ 变化。此时仅除以查看概率，保留下来的信任效应仍会影响对兴趣的解释。将房间展示日志和真实查看区分开，也有助于判断式（5）中的 $A$ 是否可直接测量。

### 6.5 从单轮修正到多轮反馈

![图 4　七类偏差与数据不均衡的相互作用](assets/2023-TOIS-Bias-and-debias/figure-04.png)

**图 4　七类偏差与数据不均衡的相互作用**

图 4 左侧将数据偏差按作用环节排列。选择与曝光首先决定能观察到谁的反馈，从众改变用户判断，位置同时影响观察和判断。不同过程都可能使日志集中在某些项目、用户或位置上，形成上方的数据不均衡（Data Imbalance）。模型学习这种分布时，再叠加自身的归纳偏置，可能在结果端形成流行度偏差或不公平。

顺着图底部的箭头，推荐结果改变用户接下来看到的项目，新的反馈又写回数据。图中的细线还表示数据不均衡可以进一步影响从众、选择与曝光。例如，某主播积累较多互动后，系统更容易展示其直播间，观众也更可能看到较高热度或已有评价。下一轮日志对该主播的覆盖随之增加。这些箭头表达论文整理出的可能机制，其方向和强度需要用分时段观测或干预检验。

相应地，一次离线评估回答的是固定数据和目标分布下的估计问题。若研究目标包括新主播或长尾房间获得机会后的变化，就要观察分发、反馈与重新训练的多个周期。综述讨论的随机探索（Randomized Exploration）可以让部分原本较少展示的候选项目获得已知展示机会。之后可比较不同轮次的曝光、进房和再次推荐，判断机会变化是否传导到后续排序。

## 七、参考文献

1. Chen, J., Dong, H., Wang, X., Feng, F., Wang, M., & He, X. (2023). Bias and debias in recommender system: A survey and future directions. *ACM Transactions on Information Systems, 41*(3), Article 67, 1–39. [https://doi.org/10.1145/3564284](https://doi.org/10.1145/3564284)
2. Wang, X., Zhang, R., Sun, Y., & Qi, J. (2019). Doubly robust joint learning for recommendation on data missing not at random. In *Proceedings of the 36th International Conference on Machine Learning*, PMLR 97, 6638–6647. [PMLR](https://proceedings.mlr.press/v97/wang19n.html)
3. Marlin, B. M., Zemel, R. S., Roweis, S., & Slaney, M. (2007). Collaborative filtering and the missing at random assumption. In *Proceedings of the Twenty-Third Conference on Uncertainty in Artificial Intelligence*, 267–275.
