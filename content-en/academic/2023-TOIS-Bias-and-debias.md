---
title: "Bias and debias in recommender system: A survey and future directions"
slug: bias-and-debias
type: academic
tags: [bias|Bias, debias|Debias, recommender-system|Recommender System, feedback-loop|Feedback Loop, paper-notes|Paper Notes]
date: 2026-12-08T14:33:57.000Z
visibility: public
status: published
summary: "Chen et al. survey seven biases in recommender systems along the collection–learning–serving–feedback loop, explaining how selection, exposure, conformity, position, inductive and popularity bias and unfairness arise. They compare propensity scoring, imputation, doubly robust estimation and click models, and discuss bias amplification, multi-round feedback and evaluation designs for livestream settings."
authors: [Jiawei Chen, Hande Dong, Xiang Wang, Fuli Feng, Meng Wang, Xiangnan He]
venue: ACM Transactions on Information Systems
year: 2023
---

# Bias and debias in recommender system: A survey and future directions

**Table 1. Publication details**

| Field | Details |
|---|---|
| Title | Bias and debias in recommender system: A survey and future directions |
| Authors | Jiawei Chen, Hande Dong, Xiang Wang, Fuli Feng, Meng Wang, Xiangnan He |
| Publication | ACM Transactions on Information Systems, 41(3), Article 67 (February 2023) |
| CCS Concepts | Information systems → Recommender systems |
| DOI | [10.1145/3564284](https://doi.org/10.1145/3564284) |

![Figure 1. First page of the ACM publication](assets/2023-TOIS-Bias-and-debias/figure-01.png)

**Figure 1. First page of the ACM publication**

## 1. Research phenomenon

When a viewer enters a livestream from a recommendation feed, the platform logs a room entry. A room with no entry record may have been offline, omitted by the recommender, or placed far enough down the feed that the viewer never examined its card. Even when the viewer examines the card, its position, the displayed audience count, or familiarity with the streamer can affect the decision to enter.

These mechanisms matter because the recommender learns from the resulting logs and then determines what viewers will see next. A streamer who receives more exposure can accumulate more positive interactions. When a new model interprets those interactions as evidence of relevance and moves the streamer higher in the rankings, the initial difference in exposure can persist across several rounds of recommendations.

## 2. Research question and scientific rationale

The survey asks where bias arises in recommendation, how biases propagate through the system, and which debiasing methods address the underlying mechanisms.

The first question concerns the difference between **the observed data and the target distribution**. Predicting room entry under the existing feed and estimating entry probabilities under comparable display conditions are distinct tasks. The first uses outcomes from the current system. The second requires evidence about what viewers would do under different exposure conditions.

The second concerns **the process that generates feedback**. Exposure can determine whether a response is observable at all. Social signals can change the response itself. Rank can do both by affecting whether a user examines an item and how much they trust it after examination.

The third concerns **the effect of deploying a recommender**. Accuracy, exposure for different providers, and the range of content that users see over time are different outcomes. The authors connect them through the recommendation feedback loop, in which the deployed system influences the data used for subsequent learning.

## 3. The survey's framework

The authors review more than 180 studies. They searched major recommendation, retrieval, and data mining venues for work from 2010 to 2021 and expanded the collection through citation links. They organize the literature around three stages of a recommender system and use distributional comparisons and causal graphs to explain how biases arise.

![Figure 2. Feedback loop in recommendation and sources of bias](assets/2023-TOIS-Bias-and-debias/figure-02.png)

**Figure 2. Feedback loop in recommendation and sources of bias**

Read the left panel from the user. During **collection**, the system records behavior such as clicks and ratings. During **learning**, the recommender uses those data to predict how users will respond to items. During **serving**, it presents a ranked list of top-$N$ recommendations. Users' responses to that list supply the next round of data.

The right panel locates each bias in this process. Four data biases arise in the generation or collection of feedback. Inductive bias enters at the learning stage. Popularity bias and unfairness are reflected in recommendation results. **Bias amplification** occurs across stages when serving and subsequent collection reinforce existing differences.

**Table 2. Seven types of bias and how they enter the recommendation process**

| Stage | Bias | Mechanism and analysis |
|---|---|---|
| User → Data | Selection bias | Users decide which items to rate. If the decision depends on the rating, the observed sample can differ from the target population. Model observation probabilities or impute missing feedback. |
| User → Data | Exposure bias | Users encounter only a subset of items. An unobserved interaction can reflect a lack of exposure or a lack of interest. Use exposure logs or model the exposure process. |
| User → Data | Conformity bias | Ratings, comments, and popularity signals can change user judgments. Use variation in these signals to study their effects. |
| User → Data | Position bias | Higher ranks can increase both examination and trust. Vary or model position to separate those mechanisms where the data allow. |
| Data → Model | Inductive bias | Model structure and learning rules constrain generalization. Assess how these assumptions affect predictions. |
| Model → User | Popularity bias | Popular items receive disproportionate exposure relative to a defined reference. Compare exposure across popularity groups or constrain concentration in the ranking objective. |
| Model → User | Unfairness | Users, providers, or groups face systematically different outcomes. Specify the affected parties, criterion, and comparator before selecting an intervention. |

## 4. How the main debiasing approaches work

### 4.1 Determine why some feedback is missing

For explicit feedback, the choice to submit a rating can depend on the rating the user would give. The survey discusses a study by Marlin et al. (2007) that compared user-selected song ratings with ratings of randomly selected songs. Users were more likely to volunteer ratings for songs they liked and to rate songs they found especially good or bad. For implicit feedback, such as room entry or following a streamer, a missing interaction may reflect either lack of exposure or lack of interest after exposure.

**Propensity-based methods** give more weight to observations with a lower probability of being recorded. **Imputation** uses a model to estimate missing feedback or prediction errors. **Doubly robust estimation** combines the two by using weighted observed errors to correct the imputed errors. Their applicability depends on the available information about observation probabilities and the assumptions used to estimate missing outcomes.

### 4.2 Identify how the interface changes behavior

A displayed viewer count can convey information about a room or encourage viewers to follow the crowd. Comparing room-entry rates by the observed viewer count alone can mix together room quality, exposure from the recommender, and the effect of the displayed count. To study the last mechanism, the comparison must hold other conditions sufficiently stable, for example by varying the displayed information across comparable viewers.

Rank can affect behavior through **examination** and **trust**. A card near the top of the feed is more likely to be examined. A viewer who examines it may also regard its position as a sign that the platform recommends it more strongly. Varying rank among eligible items can help estimate the overall effect of position. Separating examination from trust requires additional information or assumptions about click behavior.

### 4.3 Evaluate model assumptions and recommendation outcomes separately

An **inductive bias** determines how a model generalizes beyond the training data. For example, matrix factorization uses low-dimensional latent factors and predicts a score from their inner product. This assumption can support generalization with sparse data. The evaluation can then examine which user or item characteristics receive more weight under that model, its sampling scheme, and its training objective.

To assess **popularity bias**, the reference distribution matters. Popular rooms may genuinely interest some users. A comparison might use users' historical preferences for popular content or the exposure shares of streamers with comparable relevance and availability. The survey discusses approaches such as regularization, adversarial learning, and causal modeling.

For **fairness**, the affected party and the allocation being evaluated must be explicit. On the user side, one might ask whether different groups have comparable opportunities to receive relevant recommendations. On the provider side, one might ask whether comparable streamers have comparable visibility. Reweighting and ranking constraints can change these allocations, and the corresponding evaluation should measure the outcome the intervention targets.

## 5. Main conclusions and implications for livestream research

### 5.1 What the survey establishes

**Recommendation logs reflect both user behavior and the serving policy.** How the logs were generated determines which population, candidates, and exposure conditions an offline evaluation can represent.

**Several mechanisms can operate in the same interaction.** An entry from the first position can reflect a greater chance of examination, trust in the ranking, and a response to displayed popularity. A study should state which mechanism its adjustment addresses and which mechanisms remain part of the observed response.

**Recommendation biases can evolve across rounds of feedback.** The survey identifies directions including propensity estimation and the bias-variance trade-off, joint treatment of multiple biases, improved evaluation, auxiliary knowledge, causal explanations, dynamic bias, beneficial and harmful forms of bias, and the trade-off between accuracy and fairness.

### 5.2 Worked application using KuaiLive-M3

A unit of analysis for room-entry prediction is a viewer-session pair at a particular decision time. Use start and end timestamps in `live_room_meta.parquet` to reconstruct which sessions in the sample were live at that time. Align interaction events with `live_show.parquet` by viewer, session, and time to distinguish observed entries, logged impressions without entry, and pairs for which exposure is undocumented. End timestamps can establish historical availability retrospectively. Model features should reflect the information available at prediction time.

Logged impressions without entry support analysis of room entry under the recorded display conditions. Sampling live rooms without an exposure record answers a different question, whose interpretation depends on the candidate population and sampling rule. Estimating the effect of rank or the value of a new serving policy would require information such as position, known assignment probabilities, or a design that varies the relevant exposure conditions.

Define popularity using information available before the recommendation, such as the current audience count or the streamer's historical room entries. Session-level analysis asks how visibility is distributed across individual streams. Streamer-level analysis asks whether exposure remains concentrated among a few providers across sessions. This example applies the survey's framework to the local [KuaiLive-M3 dataset report (Chinese)](2026-KuaiLive-M3-dataset-report.md).

## 6. Technical reading

### 6.1 Causal paths for four types of data bias

![Figure 3. Causal graphs of four types of data bias](assets/2023-TOIS-Bias-and-debias/figure-03.png)

**Figure 3. Causal graphs of four types of data bias**

$U$ denotes the user, $I$ the item, $R$ the feedback label, and $S$ the observation indicator. $S=1$ means that the feedback is observed. $E$ denotes exposure, $P$ public opinion, and $Q$ item position. All four panels retain a direct path from user and item to feedback. Each panel adds a different mechanism.

1. **Selection bias, Figure 3(a).** The path $R\to S$ allows rating submission to depend on the underlying rating. User and item characteristics can also affect submission. Conditioning on $S=1$ can induce an association through the common effect $S$. If observation still depends on an unobserved rating after accounting for observed information, the ratings are **missing not at random (MNAR)**.
2. **Exposure bias, Figure 3(b).** The user and item affect exposure, and both $E$ and $R$ affect $S$. An observed positive interaction requires an opportunity to encounter the item and a positive response. If the user never encounters the item, the log cannot reveal how they would have responded to it.
3. **Conformity bias, Figure 3(c).** Public opinion $P$ affects $R$. Even complete recording would preserve the influence of public opinion on each response. Predicting behavior in the current interface and estimating behavior under an interface without the social signal therefore call for different targets.
4. **Position bias, Figure 3(d).** $Q\to E\to S$ represents rank-dependent exposure, and $Q\to R\to S$ represents a change in user judgment due to rank. The existing policy also assigns positions based on users and items. A raw comparison across ranks can therefore conflate the effect of position with the relevance signals used to rank items.

### 6.2 Target risk and inverse propensity scoring

Let $f_\theta$ predict feedback for a user-item pair. Let $\ell$ measure the discrepancy between the prediction and feedback $R$. The expected loss under the target distribution $p_E$ is

$$
L_E(\theta)
=
\mathbb{E}_{(U,I,R)\sim p_E}
\big[\ell(f_\theta(U,I),R)\big].
\tag{1}
$$

Training samples come from the observed distribution $p_T$. Even with the same loss, $p_T$ and $p_E$ may assign different weights to users and items. The survey illustrates the difference with equally weighted user-item pairs. For livestreams, the target candidate set can instead depend on time and room availability.

Suppose the target contains $N$ equally weighted pairs. For a fixed prediction model, let $\ell_j$ denote the loss for pair $j$, $S_j$ indicate whether it is observed, and $\pi_j=\Pr(S_j=1)$ denote its observation propensity. The inverse propensity score (IPS) estimator is

$$
\widehat L_{\mathrm{IPS}}
=
\frac{1}{N}\sum_{j=1}^{N}
\frac{S_j\ell_j}{\pi_j}.
\tag{2}
$$

Unobserved pairs contribute zero. When each propensity is positive and correctly specified and the observation process reveals an otherwise fixed loss, $\mathbb E[S_j\ell_j/\pi_j]=\ell_j$. For example, two groups of 100 pairs observed with probabilities $0.8$ and $0.2$ yield about 80 and 20 observations on average. Weights of $1.25$ and $5$ bring the expected aggregate weights back to 100 in each group.

A group with zero observation probability falls outside the support of the logs. Small propensities give a few observations large weights and can increase variance. Weight clipping can reduce variance while changing the expected contribution of the clipped observations. In off-policy evaluation, a related weight is the ratio of the target policy's and the logging policy's probabilities of choosing the same action in a given context. That ratio addresses a change in serving policy, while Equation (2) addresses observation of a loss over a specified population.

### 6.3 Doubly robust estimation

Following the approach of Wang et al. (2019) discussed in the survey, let $\widehat\ell_j$ be the imputed prediction error and $\widehat\pi_j$ the estimated propensity. The estimator is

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

The first term supplies an imputed error for every pair. The second term corrects that error using the observed residual. For example, if the imputation model understates prediction error for a group of rooms, positive residuals on observed pairs raise the estimate. The imputation model estimates prediction error directly and can differ from the model that predicts ratings.

Treating the auxiliary estimates as fixed and taking the expectation over the observation process gives the per-pair bias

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

The product vanishes if the propensity is correct or the imputed error equals the true error. When both are misspecified, their errors jointly determine the remaining bias. If missingness depends on unobserved feedback, identifying the relevant propensities or errors still requires assumptions or additional data.

### 6.4 Examination and click behavior

The **position-based model (PBM)** separates examining an item from clicking it. Let $C=1$ denote a click, $A=1$ denote examination, and $q$ denote position. Suppose examination is necessary for a click, the examination probability depends only on position, and position has no further effect on clicking after examination given the user and item. Then

$$
\Pr(C=1\mid u,i,q)
=
\Pr(A=1\mid q)\,
\Pr(C=1\mid u,i,A=1).
\tag{5}
$$

If the examination probability is $0.5$ and the probability of clicking after examination is $0.4$, the overall click probability is $0.2$. When users trust a highly ranked item more even after examining it, the second probability also depends on $q$. Weighting by inverse examination probability alone leaves that trust effect in the response. In a livestream feed, a logged impression establishes the platform's recorded exposure event. Whether this event measures examination depends on how the impression was logged.

### 6.5 Bias amplification across recommendation cycles

![Figure 4. Relations between seven types of biases](assets/2023-TOIS-Bias-and-debias/figure-04.png)

**Figure 4. Relations between seven types of biases**

The left side distinguishes biases in what is observed from biases in user judgment. Selection and exposure affect observation, conformity affects judgment, and position can affect both. These processes can contribute to **data imbalance**. During training, the recommender learns from that distribution. Its own inductive bias also shapes the results and can contribute to popularity bias or unfairness.

The lower arrow shows how serving changes the next round of observations. The thinner arrows show that existing imbalance can also reinforce some data biases. For example, a streamer with a large interaction history may receive more exposure while the visible social signals encourage more viewers to enter. Subsequent logs then contain even more feedback for that streamer. The figure identifies possible mechanisms. Their strength depends on the setting and the serving policy.

An offline evaluation concerns a specified dataset and target distribution. To examine whether new or long-tail streamers gain visibility over time, a study needs to follow exposure, feedback, and model updates across rounds. Randomized exploration can give some underexposed eligible items known probabilities of being shown. Tracking their exposure, entries, and subsequent recommendations can then show whether the initial change persists.

## 7. References

Chen, J., Dong, H., Wang, X., Feng, F., Wang, M., & He, X. (2023). Bias and debias in recommender system: A survey and future directions. *ACM Transactions on Information Systems, 41*(3), Article 67, 1-39. [https://doi.org/10.1145/3564284](https://doi.org/10.1145/3564284)
