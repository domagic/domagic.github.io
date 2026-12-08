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

**Table 1. Basic paper information**

<table style="border-collapse:collapse;border:0;border-top:2px solid currentColor;border-bottom:2px solid currentColor">
<thead>
<tr><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">Item</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">Content</th></tr>
</thead>
<tbody>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Original title</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Bias and debias in recommender system: A survey and future directions</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Authors</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Jiawei Chen, Hande Dong, Xiang Wang, Fuli Feng, Meng Wang, Xiangnan He</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Publication</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">ACM Transactions on Information Systems, 41(3), Article 67 (February 2023)</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">CCS Concepts</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Information systems → Recommender systems</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">DOI</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em"><a href="https://doi.org/10.1145/3564284">10.1145/3564284</a></td></tr>
</tbody>
</table>

![Figure 1. First page of the ACM published article](assets/2023-TOIS-Bias-and-debias/figure-01.png)

**Figure 1. First page of the ACM published article**

## 1. The phenomenon: How do room-entry records arise?

When a user taps into a livestream room from a recommendation page, the platform records one room entry. If a room has no entry record, the reasons may differ. It may not have started streaming yet, it may be live but not recommended, or it may appear lower on the page and go unseen before the user scrolls away. Even if the user did see the card, whether they entered may depend on its position, the viewer count, or their familiarity with the streamer. Looking only at entry logs, all of these cases appear as the same outcome.

This creates two consecutive problems for recommendation learning. First, which rooms a user can encounter is already controlled by the existing system. When a model learns from logs, top streamers generally have more opportunities to accumulate positive feedback, while newly opened rooms must enter ranking with less information. Second, the new model determines the next round of displays, further shaping what feedback can be collected. If a room has more entry records because it was shown more often early on, and the system raises its rank accordingly, an early difference in opportunity can persist across multiple rounds of recommendation.

The survey places these phenomena in the **recommendation feedback loop**. It examines who generates data and under what conditions, how models turn these observations into rankings, and how rankings change the opportunities available to users and content providers in the next round. Livestreaming is just one application; the same logic applies to product, film, and feed recommendation.

## 2. Research questions and scientific questions

**Research questions.** Where do biases in recommender systems arise, and through what mechanisms do they propagate? Given a research objective and data conditions, which class of debiasing method should be chosen?

The first-level scientific question is **the gap between observation and target**. If a researcher wants to estimate how a user would react upon encountering an item, historical logs record only items selected by the old policy and a subset of user behaviors. Even if prediction on the logs is accurate, model behavior for under-displayed items, other positions, or a new policy remains to be established. Debiasing must first specify the estimand: for example, whether the goal is to predict entry within the current page, or to estimate the entry probability of different rooms under the same display conditions. These two targets require different data and identification conditions.

The second level is **how feedback is formed**. Some mechanisms change whether a piece of feedback can be recorded, such as whether a user saw the recommended card. Others change the feedback a user actually gives, such as a user raising their judgment of a room's popularity after seeing a larger viewer count. The former can be approached through observation probabilities; the latter requires explaining how external signals alter user responses. Ranking position can act on both stages at once.

The third level is **how recommendation outcomes affect the next round of the system**. Prediction accuracy, the display opportunities of different streamers, and the distribution of content a user sees over time are distinct objects of study. Even if a debiasing method improves offline prediction in one round, subsequent observation is needed to determine whether it changes the feedback opportunities of new streamers and whether that change persists.

## 3. The authors' analytical framework

This is a literature survey covering more than 180 studies. The authors searched research from 2010 to 2021 in major journals and conferences across recommendation, retrieval, and data mining, then expanded the corpus along citation links. They organize prior work around the recommendation feedback loop and explain the mechanisms of different biases through statistical distributions, causal graphs, and representative methods. The paper's main outputs are a bias taxonomy and a framework of methods. Evidence for each method comes from its corresponding study, and application requires attention to the specific feedback type and identification assumptions.

![Figure 2. The recommendation feedback loop and biases at each stage](assets/2023-TOIS-Bias-and-debias/figure-02.png)

**Figure 2. The recommendation feedback loop and biases at each stage**

In Figure 2, read from the user on the left along the arrows. First, users browse, click, or rate, and the system writes these behaviors into logs at the **collection** stage. Second, the algorithm uses the logs for **learning**, summarizing historical behavior into predictions about users and items. Finally, the system provides the top $N$ recommendations at the **serving** stage. Users' reactions to this set become the next round of logs.

The right side places biases at the corresponding locations. Selection, exposure, conformity, and position bias arise mainly during feedback formation and collection. Inductive bias is a model assumption introduced at the learning stage. Popularity bias and unfairness appear in recommendation outcomes. Bias amplification, in the center of the figure, spans all three stages and describes how existing biases accumulate over multiple rounds of recommendation.

**Table 2. Seven types of bias in recommender systems and their analytical entry points**

<table style="border-collapse:collapse;border:0;border-top:2px solid currentColor;border-bottom:2px solid currentColor">
<thead>
<tr><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">Stage</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">Type</th><th scope="col" style="border:0;border-bottom:1px solid currentColor;text-align:left;padding:0.35em 0.6em">Mechanism and analytical entry point</th></tr>
</thead>
<tbody>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">User → Data</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Selection bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Users choose which items to rate. If willingness to rate depends on the rating itself, submitted ratings deviate from the target population. One can examine the missingness mechanism, estimate the probability that a rating is recorded, or impute missing ratings.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">User → Data</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Exposure bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Users encounter only a subset of items. No click may mean no exposure, or exposure without interest. One can use exposure logs or model the exposure mechanism explicitly.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">User → Data</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Conformity bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Public ratings, comments, or popularity influence users' judgments. Changes in social signals can help separate original preferences from social influence.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">User → Data</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Position bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Higher positions can increase the chance of being seen and can raise click propensity because users trust the ranking. Position changes can estimate display effects, or viewing and trust can be modeled separately.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Data → Model</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Inductive bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">A model uses structure or learning rules to constrain how it generalizes from history to unseen instances. One should judge, for the task at hand, when such a constraint aids generalization and which predictions it affects.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Model → User</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Popularity bias</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Relative to a given reference, the system gives popular items too many recommendation opportunities. One can compare exposure shares across popularity bands and control the concentration of popular items in the ranking objective.</td></tr>
<tr><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Model → User</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Unfairness</td><td style="border:0;text-align:left;vertical-align:top;padding:0.35em 0.6em">Recommendations systematically differ in how they treat user groups, content providers, or individuals. One should first specify the affected parties, the fairness criterion, and the comparison conditions before choosing data reweighting, regularization, or other methods.</td></tr>
</tbody>
</table>

## 4. Quick reading: Matching bias mechanisms to debiasing methods

### 4.1 When logs cover only some users and items, explain first how missingness arises

Selection bias and exposure bias both make logs incomplete, but their analytical starting points differ. With **explicit feedback**, users may rate only when they are very satisfied or very dissatisfied. To estimate the average rating all users would give to items they have seen, computing the mean of submitted ratings overweights extreme evaluations. The survey cites Marlin et al. (2007), who asked users to rate randomly chosen songs and compared these with ratings of self-selected songs; volunteered ratings were more positive toward liked songs, and unusually good or bad songs were also more likely to be rated. With **implicit feedback**, entering a room, following, or watch time are usage behaviors. If a person has no entry record for a room, it may even be unknown whether a candidate card ever reached them.

Propensity score methods focus on which feedback is more likely to appear: if a piece of feedback has a low recording probability, it receives a larger weight in the analysis. Imputation methods use a model to estimate missing feedback or prediction errors. Doubly robust estimation combines both sources, using observed data to correct imputed values. The choice depends on whether existing logs can support estimation of observation probabilities and whether predictions for unobserved parts are credible.

### 4.2 When the display environment changes user behavior, decompose the influence paths

Conformity bias concerns how other people's behavior affects a user's response. A live viewer count, for example, may signal content quality, or it may simply make a user inclined toward a crowded room. To estimate how entry into the same room changes under different popularity displays, one must compare comparable users under different display conditions. Explaining clicks using the platform's existing viewer count alone tends to mix room quality, ranking policy, and user response.

Position bias contains at least two paths. A room in the first screen is more likely to be seen — a difference in viewing opportunity. After seeing the card, a user may trust it more because it is ranked high; this is **trust bias**. Position swaps can estimate the overall effect of ranking on behavior. To separate the two paths further, one needs additional viewing information or a testable click model.

### 4.3 Models and their outputs should be evaluated against the research objective

Inductive bias determines how a model generalizes learned patterns. Matrix factorization, for example, represents users and items with a small number of latent dimensions and predicts relevance through an inner product. This structure lets the model make predictions even with sparse data. Evaluation can then ask which item features become more influential in ranking because of the model's structure, sampling rules, or optimization objective.

Popularity bias requires a reference. Popular streamers' content may genuinely match some viewers' preferences. A researcher can first define a reference distribution — for example, users' historical popularity preferences, or the exposure shares of streamers with similar relevance and streaming conditions — and then judge whether popular items are over-recommended. Corresponding methods include adding regularization to the ranking loss, constraining representations with adversarial learning, or using causal modeling to separate the effects of popularity and user interest on behavior.

Fairness can concern users or content providers. User-side fairness can address the opportunities of different groups to receive relevant results. Provider-side fairness can address whether streamers in similar conditions receive comparable visibility. For this problem, model reweighting or ranking constraints change how opportunities are allocated, and evaluation metrics should directly reflect that goal.

## 5. Core conclusions and applications to livestream research

### 5.1 What the survey concludes

**Recommendation data is jointly generated by user behavior and platform policy.** The scope of inference a historical log can support depends on what the system displayed, how users noticed it, and when feedback was left. Only after defining the target population, candidate set, and display conditions can a researcher interpret what an offline result represents.

**Different biases have different generating mechanisms, and a single behavior can embody several at once.** An entry record from a top-ranked room may reflect higher exposure opportunity, trust in the ranking, and a reaction to the room's popularity at the same time. Correcting one mechanism answers the question corresponding to that mechanism. When multiple biases coexist, a study should state which paths a model corrects and how the others enter the interpretation.

**Biases change as the system updates.** The authors list dynamic bias, joint treatment of multiple biases, and more reliable debiasing evaluation as future directions. They also discuss the bias–variance trade-off in propensity estimation, using auxiliary knowledge to reduce information sparsity, expressing mechanisms with causal graphs, distinguishing beneficial from harmful bias, and the accuracy–fairness trade-off. All of these require researchers to define first which differences they wish to preserve, reduce, or compare, and then choose evidence that reflects that goal.

### 5.2 An example: Entry prediction with KuaiLive-M3

When using the [KuaiLive-M3 dataset](2026-KuaiLive-M3-dataset-report.md) to study room entry, the unit of observation can be defined as **one livestream faced by one user at one moment**. Use the start and end times in the room metadata file `live_room_meta.parquet` to define rooms that were online at that moment within the sample, then align interaction files with the exposure file `live_show.parquet` by user, session, and time. This distinguishes three cases: entered the room, recorded as exposed but not entered, and no exposure record. If the goal is real-time recommendation at the prediction moment, end times are suitable for reconstructing historical online intervals after the fact, but model inputs must remain limited to information available at that moment.

This distinction changes the meaning of an offline experiment. For samples recorded as exposed but not entered, the labels support analysis of entry behavior under the logged display conditions. For online rooms with no exposure record, the sampling rule and target candidate distribution must be specified before they enter an entry-prediction ranking. Treating both types as the same negative feedback mixes which rooms the old policy displayed more often into the estimate of user interest. Exposure events in the data files should also be read according to their logging definition. If list position, actual viewing, or known serving probabilities are absent, additional data are needed to estimate position effects, or inverse propensity weighting is needed to evaluate a new policy.

For popularity, one can define warmth by the viewer count before the prediction moment or by a streamer's historical entry volume, then compare recommendation and actual display results across groups. At the **live session** level, the question is how much visibility one session's content receives. At the **streamer** level, the question is whether display opportunities concentrate over time among a few providers. When the same streamer goes live multiple times, these two analyses can yield different conclusions. The applications above are research-design ideas derived from the survey's framework.

## 6. Advanced reading: Causal paths, estimands and feedback loops

### 6.1 Four data biases read from causal graphs

![Figure 3. Causal graphs of four data biases](assets/2023-TOIS-Bias-and-debias/figure-03.png)

**Figure 3. Causal graphs of four data biases**

In the figure, $U$ is the user, $I$ the item, $R$ the feedback label, and $S$ the observation indicator, with $S=1$ meaning the label was recorded. $E$ denotes exposure, $P$ public opinion, and $Q$ item position. All four graphs retain the direct effects of user and item on feedback. Blue paths show the mechanism through which each bias acts on feedback or observation.

1. **Selection bias | Figure 3(a).** $R\to S$ indicates that users may decide whether to submit a rating based on their reaction. $U\to S$ and $I\to S$ indicate that rating probabilities may also differ across users and items. For ratings, if the latent rating affects whether it is missing even after conditioning on user and item information, the missingness is **missing not at random (MNAR)**. The graph represents $S$ as a joint outcome of feedback and user/item characteristics. Analyzing only the $S=1$ sample introduces additional associations from this joint selection. Extrapolating from rated samples to a broader target population requires characterizing the selection mechanism.

2. **Exposure bias | Figure 3(b).** $U$ and $I$ affect $E$, and $E$ together with $R$ points to $S$. In the implicit-feedback setting summarized by the graph, a recordable positive interaction requires both an exposure opportunity and a user response. If a user was never recommended the item, the log cannot reveal whether they would have interacted with it when exposed.

3. **Conformity bias | Figure 3(c).** Besides directly affecting $R$, $U$ and $I$ can also influence it through public opinion $P$. For example, due to community relationships or content type, users encounter different reviews. Even if a researcher could collect every user's feedback, that feedback may still contain social influence. If the target is to predict reactions in the current interface, public opinion can be relevant predictive information. If the target is to estimate reactions when public opinion is not shown, the corresponding intervention conditions must be specified.

4. **Position bias | Figure 3(d).** Position $Q$ acts on observation through both $Q\to E\to S$ and $Q\to R\to S$. The former corresponds to higher-ranked content being more likely to be viewed; the latter to a user who has seen the item still changing their judgment because of its position. The old policy in turn assigns positions based on users and items. When comparing click-through rates of the first and last positions directly, the position effect is thus mixed with the policy's original relevance judgments.

### 6.2 Risk estimation and inverse propensity scoring

Let the model $f_\theta$ predict feedback from user $U$ and item $I$. The loss function $\ell$ measures the gap between the prediction and feedback $R$. With the target distribution $p_E$ as reference, the target risk is

$$
L_E(\theta)
=
\mathbb{E}_{(U,I,R)\sim p_E}
\big[\ell(f_\theta(U,I),R)\big].
\tag{1}
$$

Training actually samples from the historical observed distribution $p_T$. Even with the same loss function, the two distributions may assign different weights to users, items, and feedback. The survey illustrates this with rating evaluation that weights users and items equally. For livestreaming, who is eligible to receive a recommendation at a given time, and which rooms are online then, should enter the definition of the target set.

For $N$ equally weighted user–item pairs in a given target set, let $\ell_j$ be the loss of the $j$-th pair under a fixed model, $S_j$ indicate whether that loss can be observed, and $\pi_j=\Pr(S_j=1)$ its observation propensity. The inverse propensity scoring (IPS) estimator is

$$
\widehat L_{\mathrm{IPS}}
=
\frac{1}{N}\sum_{j=1}^{N}
\frac{S_j\ell_j}{\pi_j}.
\tag{2}
$$

When $S_j=0$, the term contributes zero and its loss need not be known. If every $\pi_j>0$ and the observation probabilities are correct, and the observation process only determines whether an established loss is visible, then $\mathbb E[S_j\ell_j/\pi_j]=\ell_j$. For example, if two equal-sized groups have recording probabilities of $0.8$ and $0.2$, every 100 pairs leave about 80 and 20 records respectively. Weighting by $1.25$ and $5$ makes the total weight of each group's records equal to 100 in expectation, restoring equal weighting in the target.

This also explains the boundaries of estimation. When the recording probability is zero, the data lack support. When it is very low, a few samples carry large weights and variance rises. Weight clipping limits the maximum weight, reducing variance while changing the expected contribution of clipped samples. When estimating the effect of a new ranking policy, another common weight is the ratio of target-policy to logging-policy probability for the same action. Here an "action" is the item or list selected for display and must be defined according to the unit of analysis. That ratio and the recording probability of a loss in equation (2) correspond to different estimation tasks.

### 6.3 How doubly robust estimation corrects imputation error

Using Wang et al. (2019) on prediction-error estimation as an example, let $\widehat\ell_j$ be the imputation model's estimate of the $j$-th prediction error and $\widehat\pi_j$ the estimated observation propensity. The doubly robust estimator can be written as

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

The first term in brackets provides an initial estimate for all target objects. The second term uses only observed objects, adding back a weighted residual of "actual error minus imputed error." For example, if the entry-prediction errors of a group of rooms are systematically underestimated by the imputation model, then when real feedback is observed, the positive residual on those samples corrects the mean error upward. Equation (3) imputes the prediction error and may use a different model from the one used for predicted ratings.

Treating the estimated auxiliary quantities as fixed and taking expectations over the observation process for the same term, the bias relative to the true error is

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

The product is zero as long as the propensity is correct here, or the imputation error equals the true prediction error. If both are inaccurate, the remaining bias depends on how they co-vary. In practice, whether reliable auxiliary quantities can be obtained still depends on observable information, sample coverage, and model specification. In particular, when missingness depends on unobserved feedback, the doubly robust property alone cannot identify the missingness mechanism from logs.

### 6.4 Explaining position effects with click models

A position-based model (PBM) describes a click with two events. Let $C=1$ denote a click, $A=1$ denote that the user actually examined the item, and $q$ its position. If a click requires examination, examination probability depends only on position, and given user and item, position no longer affects the probability of clicking after examination, then

$$
\Pr(C=1\mid u,i,q)
=
\Pr(A=1\mid q)\,
\Pr(C=1\mid u,i,A=1).
\tag{5}
$$

The first term is the viewing opportunity created by position. For example, if the examination probability at a position is $0.5$ and the click probability after examination is $0.4$, the overall click-through rate at that position is $0.2$. The second term reflects a user's propensity to click after seeing the item. If users still trust higher-ranked content after seeing it, the second term also varies with $q$. In that case, dividing only by examination probability leaves the trust effect in the interpretation of interest. Distinguishing room display logs from actual viewing also helps judge whether $A$ in equation (5) can be measured directly.

### 6.5 From single-round correction to multi-round feedback

![Figure 4. Interactions among seven biases and data imbalance](assets/2023-TOIS-Bias-and-debias/figure-04.png)

**Figure 4. Interactions among seven biases and data imbalance**

On the left of Figure 4, data biases are arranged by the stage at which they act. Selection and exposure first determine whose feedback can be observed; conformity changes users' judgments; position affects both observation and judgment. Each process can concentrate logs on certain items, users, or positions, producing the **data imbalance** shown at the top. When a model learns from this distribution and adds its own inductive bias, popularity bias or unfairness can emerge on the outcome side.

Following the arrows along the bottom, recommendation outcomes change what users see next, and new feedback is written back into the data. The thin lines also indicate that data imbalance can further influence conformity, selection, and exposure. For example, once a streamer accumulates more interactions, the system is more likely to show their room, and viewers are more likely to see high popularity or existing reviews. The next round of logs then covers that streamer more. These arrows express possible mechanisms assembled by the paper; their direction and strength require time-segmented observation or interventions to verify.

Accordingly, a single offline evaluation answers an estimation question under fixed data and a target distribution. If the research objective includes changes in the opportunities available to new streamers or long-tail rooms, one must observe multiple cycles of distribution, feedback, and retraining. The randomized exploration discussed in the survey can give some previously under-displayed candidates a known display opportunity. One can then compare exposure, entries, and subsequent recommendation across rounds to judge whether a change in opportunity propagates into later rankings.

## 7. References

1. Chen, J., Dong, H., Wang, X., Feng, F., Wang, M., & He, X. (2023). Bias and debias in recommender system: A survey and future directions. *ACM Transactions on Information Systems, 41*(3), Article 67, 1–39. [https://doi.org/10.1145/3564284](https://doi.org/10.1145/3564284)
2. Wang, X., Zhang, R., Sun, Y., & Qi, J. (2019). Doubly robust joint learning for recommendation on data missing not at random. In *Proceedings of the 36th International Conference on Machine Learning*, PMLR 97, 6638–6647. [PMLR](https://proceedings.mlr.press/v97/wang19n.html)
3. Marlin, B. M., Zemel, R. S., Roweis, S., & Slaney, M. (2007). Collaborative filtering and the missing at random assumption. In *Proceedings of the Twenty-Third Conference on Uncertainty in Artificial Intelligence*, 267–275.
