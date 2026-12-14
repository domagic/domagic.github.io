---
title: "KuaiLive-M3: A multi-modal, multi-domain, and multi-feedback dataset for live streaming recommendation"
slug: kuailive-m3
type: academic
tags: [live-streaming|Live streaming, dataset|Dataset, multi-modal|Multimodal, cross-domain|Cross-domain, recommender-system|Recommender systems, paper-notes|Paper notes]
date: 2026-11-19T00:00:02.000Z
visibility: public
status: published
summary: "Research on live streaming recommendation lacks a dataset that simultaneously covers multimodal content, cross-domain behaviours and explicit preferences. KuaiLive-M3 aligns timestamped multimodal representations of live streaming segments and short videos, and incorporates questionnaire-based explicit feedback, supporting three benchmarks: cross-domain recommendation, highlight prediction and questionnaire-enhanced recommendation. Its data scale and benchmark results provide a reusable experimental foundation for live streaming recommendation research."
authors: [Ke Guo, Changle Qu, Jiayaqi Cheng, Xiao Zhang, Shijun Wang, Xiaoyu Zhang, Xueliang Wang, Le Zhang, Lantao Hu, Jun Xu]
venue: arXiv preprint
year: 2026
---

# KuaiLive-M3: A multi-modal, multi-domain, and multi-feedback dataset for live streaming recommendation

**Table 1. Publication details**

| Field | Content |
|---|---|
| Title | KuaiLive-M3: A multi-modal, multi-domain, and multi-feedback dataset for live streaming recommendation |
| Authors | Ke Guo, Changle Qu, Jiayaqi Cheng, Xiao Zhang, Shijun Wang, Xiaoyu Zhang, Xueliang Wang, Le Zhang, Lantao Hu, and Jun Xu |
| Publication | arXiv preprint, arXiv:2607.24862v2 [cs.IR] |
| Revision | 3 December 2026 |
| Conference | Accepted at KDD 2027 |
| ACM DOI | [10.1145/3862868.3871538](https://doi.org/10.1145/3862868.3871538) |
| Keywords | Dataset, Live Streaming, Cross-Domain Recommendation |
| Project | [KuaiLive-M3](https://imgkkk574.github.io/KuaiLive-M3/) |
| Code | [KuaiLive-M3](https://github.com/imgkkk574/KuaiLive-M3) |

![Figure 1. First page of the arXiv v2 paper](assets/2026-arx-KuaiLive-M3/figure-01.png)

**Figure 1. First page of the arXiv v2 paper**

## 1. Research phenomenon

A viewer enters a stream during a product demonstration, while another enters the same room during questions and answers. A room ID alone does not capture the content available when each viewer had to decide whether to stay. Viewing histories also span domains. A short video may introduce a viewer to a future streamer, while a video from a different creator may reveal interest in a topic. Finally, watching a stream and asking to see the streamer again measure different things. The first is observed behavior under the platform's exposure and interface. The second is a stated preference about future recommendations.

## 2. Research questions

KuaiLive-M3 asks how one dataset can support three tests. Does short-video history improve streamer recommendation? Can the model predict the engagement of the next livestream segment using only observed content? Does a viewer's stated recommendation-frequency preference improve streamer ranking when combined with play histories? The units differ: a target streamer for the first and third tests and the next retained segment of a session for the second.

## 3. Scientific questions and design

**Table 2. Research questions, data design, and benchmark tasks**

| Scientific question | Data design | Benchmark |
|---|---|---|
| How does live content evolve? | Timestamped segment embeddings and room-level embeddings | Predict the next segment&#x27;s engagement |
| How does interest transfer across domains? | Shared user and creator IDs, play histories, and embeddings | Rank live streamers using live or cross-domain histories |
| What does stated preference add? | Behavior logs and a two-level questionnaire | Compare streamer ranking with and without questionnaire feedback |

Temporal alignment connects an interaction to content that was available at the relevant time. Entity alignment connects the same users and authors across domains. Feedback alignment links what viewers did with what they said about seeing a streamer again. These three forms of alignment make it possible to test the contribution of a signal under a benchmark designed for that signal.

## 4. Dataset and benchmark overview

### 4.1 What M3 provides

![Figure 2. Overview of the KuaiLive-M3 dataset](assets/2026-arx-KuaiLive-M3/figure-02.png)

**Figure 2. Overview of the KuaiLive-M3 dataset**

In Figure 2, the author at the top can publish short videos on the left and host streams on the right. The user below can interact with both. Short videos receive video-level embeddings, while livestreams have temporally ordered segment embeddings and room-level summaries. The bottom panel gives an example of the live-only questionnaire. A viewer can ask to see the streamer whenever they go live, occasionally, or never again. A follow-up asks for reasons or suggestions. The recommendation benchmark uses the first-level response. The open-ended text provides a separate research resource.

### 4.2 Collection and coverage

The authors randomly selected active Kuaishou users with at least one play log in each of the four weeks from March 4 to March 31, 2026. They collected live and short-video interactions in the same window and randomly downsampled short-video interactions. Live play logs are supplemented by show, comment, like, share, gift, follow, and report events. A show denotes an impression without subsequent room entry. The short-video domain includes comment, like, share, and follow in addition to plays.

**Table 3. Dataset size by domain**

| Domain | Items | Play logs | Embeddings | Questionnaire responses |
|---|---|---|---|---|
| Live | 6,564,013 rooms | 35,806,596 | 6,502,107 room vectors and 88,223,794 segment vectors | 25,403 |
| Short video | 6,741,159 videos | 111,329,814 | 5,498,631 video vectors | None |

The two domains share 21,938 users and 2,185,201 creators. Of 1,061,343 active streamers, 186,895 also published short videos in the window, or 17.6%. This provides a direct author bridge in addition to shared users. The dataset uses consistently anonymized identifiers. Eligible users were randomly presented with the questionnaire, and answering was voluntary. The dataset is released under CC BY-NC-SA 4.0 for noncommercial research and education.

### 4.3 How viewing varies within and across streams

![Figure 3. Interaction patterns in the livestreaming domain](assets/2026-arx-KuaiLive-M3/figure-03.png)

**Figure 3. Interaction patterns in the livestreaming domain**

Panel (a) groups rooms by broadcast duration. The two-to-four-hour group is the largest at 32.8%. Panel (b) counts the distinct rooms visited by each sampled user, with a median of 415. Panel (c) changes the unit to the room: 60.4% of rooms were visited by just one sampled viewer. Rich histories on the user side can therefore coexist with sparse histories on the room side. Panel (d) rescales each stream's timeline to 0%-100%. Normalized concurrent viewership peaks at roughly 28% of the broadcast, then declines. An average over a whole stream would obscure this within-room pattern.

## 5. Benchmark results

### 5.1 Cross-domain streamer recommendation

The authors apply 5-core filtering separately by domain. They report 7,075,864 interactions from 21,762 viewers and 302,643 creators in the live benchmark, and 49,881,858 interactions from 21,823 viewers over 2,686,313 videos in the short-video domain. Valid live plays are positive examples. Short-video plays must exceed 10% watch progress. Interactions are divided chronologically into training, validation, and test sets in an 8:1:1 ratio. The ranked items in the target domain are streamers.

**Table 4. Selected single-domain and cross-domain results**

| Method | Type | Recall@10 | NDCG@10 | Recall@20 | NDCG@20 | Recall@40 | NDCG@40 |
|---|---|---|---|---|---|---|---|
| BPRMF | Single-domain | 0.0376 | 0.0965 | 0.0606 | 0.0917 | 0.0934 | 0.0953 |
| LightGCN | Single-domain | 0.0556 | 0.1358 | 0.0873 | 0.1278 | 0.1313 | 0.1315 |
| BiTGCF | Cross-domain | 0.0379 | 0.0898 | 0.0592 | 0.0852 | 0.0895 | 0.0889 |
| MGCCDR | Cross-domain | 0.0817 | 0.1795 | 0.1164 | 0.1651 | 0.1579 | 0.1633 |

MGCCDR leads all thirteen methods on the reported Recall and NDCG metrics. Its Recall@10 exceeds LightGCN by 2.61 percentage points. LightGCN, which uses only live-domain data, exceeds every cross-domain baseline except MGCCDR. MGCCDR models heterogeneous links among users, streamers, and short videos. The comparison suggests that how those links are modeled matters when transferring information between domains. The within-model ablation below isolates the contribution of short-video information more directly.

### 5.2 Next-segment highlight prediction

The benchmark starts with the 10,000 rooms with the most play interactions and retains rooms with at least five valid segments and five viewers. Rooms are sorted by start time and split 70%/10%/20% by room. All four models receive the same 128-dimensional embeddings. Play, like, and comment events are used to construct supervision. Room-level macro-averaged Kendall's tau assesses ranking agreement; mean average precision (mAP) evaluates binary highlight detection. The threshold delta controls the minimum label difference used to compare segment pairs.

**Table 5. Next-segment highlight prediction results**

| Method | Kendall&#x27;s tau (delta=0) | Kendall&#x27;s tau (delta=0.2) | Kendall&#x27;s tau (delta=0.4) | mAP |
|---|---|---|---|---|
| MLP | 0.1474 | 0.1248 | 0.0872 | 0.5149 |
| GRU | 0.5068 | 0.3070 | 0.2777 | 0.7776 |
| AntPivot-style | 0.5000 | 0.3055 | 0.2917 | 0.7744 |
| KuaiHL-style | 0.4988 | 0.3042 | 0.2887 | 0.7747 |

GRU leads on mAP and Kendall's tau at delta 0 and 0.2. The AntPivot-style hierarchy leads at delta 0.4, where the comparison emphasizes pairs with larger score differences. All sequential models outperform the current-segment-only MLP. The benchmark thus provides evidence for using temporal context within this high-activity room sample.

### 5.3 Questionnaire-enhanced streamer recommendation

The benchmark uses live plays as implicit feedback and the first questionnaire response as explicit feedback. Always and occasional recommendation are positive; do not recommend is negative. After full-period 5-core filtering, interactions are split with chronological leave-one-out. In the sampled evaluation, one held-out positive streamer is ranked against 99 randomly selected streamers with whom the user has never interacted.

**Table 6. Selected questionnaire-enhanced recommendation results**

| Method | NDCG@5 | NDCG@10 | HR@1 | HR@5 | HR@10 | MRR |
|---|---|---|---|---|---|---|
| GRU4Rec | 0.8942 | 0.9022 | 0.8326 | 0.9431 | 0.9673 | 0.8826 |
| GRU4Rec-M | 0.9063 | 0.9126 | 0.8511 | 0.9497 | 0.9689 | 0.8957 |
| SASRec | 0.9153 | 0.9211 | 0.8646 | 0.9554 | 0.9731 | 0.9054 |
| SASRec-M | 0.9231 | 0.9281 | 0.8742 | 0.9613 | 0.9768 | 0.9133 |
| FMLP-Rec | 0.9190 | 0.9248 | 0.8694 | 0.9583 | 0.9758 | 0.9093 |
| FMLP-Rec-M | 0.9216 | 0.9269 | 0.8722 | 0.9602 | 0.9762 | 0.9119 |
| DFN | 0.9203 | 0.9255 | 0.8671 | 0.9618 | 0.9778 | 0.9095 |

The M variants of GRU4Rec, SASRec, and FMLP-Rec incorporate questionnaire feedback as an additional behavior signal. All three improve on their own backbones across the six sampled metrics. Their average relative improvements are 1.18%, 0.77%, and 0.23%, respectively. SASRec-M leads on NDCG@5, NDCG@10, HR@1, and MRR, while DFN leads on HR@5 and HR@10. SAQRec first estimates response propensity and satisfaction and then trains the recommender using a frozen satisfaction teacher. It falls below the strongest baselines; the authors relate this to the sparsity of questionnaire supervision.

## 6. Technical reading

### 6.1 Features, labels, and the decision time

The authors use a domain-tuned industrial multimodal large language model based on MiniCPM-V-2B. Inputs include segmented clips, automatic speech recognition transcripts, titles and descriptions, and basic author information. Principal component analysis reduces live-segment embeddings to 128 dimensions and room-level aggregates to 64 dimensions. Short videos have 128-dimensional video-level representations. The release retains only live segments associated with interaction. A live segment timestamp is its end time, and the room embedding aggregates retained segments from the full session. Full-room summaries suit retrospective tasks. An online simulation can instead aggregate the segments already completed at the decision time.

**Table 7. Representative data tables and alignment units**

| Data | Examples | Key and time semantics |
|---|---|---|
| Creator profile | author_profile.csv | author_id connects author roles and attributes |
| Live viewing and lifecycle | live_interaction.csv, live_room_meta.parquet | live_id connects sessions with room start and end times |
| Impressions and event feedback | live_show.parquet, live_like.csv, live_comment.csv | Separate recorded non-entry impressions from timestamped engagement events |
| Live segment representations | live_emb_128_ts/ | live_stream_id, segment_id, and end timestamp |
| Questionnaire | live_questionnaire.csv | Match user, streamer, and room IDs |
| Short-video plays and content | photo_play.parquet, photo_emb_128.parquet | photo_id connects play events with embeddings |

### 6.2 Construction of the highlight score

Let r index rooms and k index segments. The live viewer retention rate (LVTR) divides the number of viewers who entered by the segment start and stayed through its end by the number who had entered by the start. The denominator is floored at one.

$$
\mathrm{LVTR}_{r,k}=\frac{N^{\mathrm{stay}}_{r,k}}{\max(N^{\mathrm{entered}}_{r,k},1)}.
\tag{1}
$$

If 12 out of 20 recorded entrants remain through the end, LVTR is 0.60. A viewer who first enters during the segment is outside the starting cohort. Engagement density (ED) measures active feedback using counts of like and comment events during that segment.

$$
\mathrm{ED}_{r,k}=\frac{N^{\mathrm{like}}_{r,k}+2N^{\mathrm{comment}}_{r,k}}{\max(N^{\mathrm{entered}}_{r,k},1)}.
\tag{2}
$$

Comments receive twice the weight of likes. For 20 entrants, four likes, and three comments, ED is 0.50. Because it counts events, ED is a density rather than a fraction of viewers who interacted. The authors apply separate within-room min-max normalization to the two signals.

$$
y_{r,k}=0.6\,\widetilde{\mathrm{LVTR}}_{r,k}+0.4\,\widetilde{\mathrm{ED}}_{r,k}.
\tag{3}
$$

For normalized retention 0.8 and normalized engagement density 0.5, the label is 0.68. It is a within-room measure. For binary evaluation, scores at or above that room's 70th percentile become highlights. The percentile is a label construction rule, so the full stream can be used to define it after the fact.

### 6.3 Prediction versus retrospective detection

$$
\hat y_{r,k+1}=F_\theta(\mathbf x_{r,1},\ldots,\mathbf x_{r,k}).
\tag{4}
$$

Equation (4) limits the model to segment embeddings through k. The behavior recorded in k+1 generates the target after the segment ends. MLP uses only the current representation; GRU summarizes the observed sequence. AntPivot-style uses local causal windows followed by global causal attention. KuaiHL-style applies causal self-attention over the observed sequence. Keeping features and labels comparable makes it possible to study how the models use past content.

### 6.4 Supervision for the two streamer-ranking tasks

Cross-domain recommendation uses live plays as target-domain supervision and screened short-video plays as auxiliary behavior. The shared user ID links histories, and the author ID can link short-video publishing and live hosting. In questionnaire-based ranking the first two frequency preferences collapse into the same positive class. A study that distinguishes always from occasionally would define a different target. The six ranking metrics reflect both whether the held-out streamer is retrieved and where it is placed. Candidate sampling changes the difficulty and interpretation of those metrics.

**Reading the metrics.** Recall@K measures the fraction of test targets retrieved in the first K ranks. Normalized discounted cumulative gain (NDCG) assigns greater weight to relevant results near the top. If the one held-out streamer in the questionnaire benchmark ranks third, HR@1 is zero, HR@5 is one, and the example contributes 1/3 to MRR. In highlight prediction, Kendall's tau measures within-room agreement on segment pairs. Larger deltas emphasize pairs with greater differences in ground-truth scores. Mean average precision uses binary labels and measures how early highlights appear in the ranking. A model can find clear highlights while misordering segments of intermediate intensity.

**Optimization and model selection.** Cross-domain baselines use RecBole or author implementations, 64-dimensional embeddings, batches of 2,048, and AdamW. Learning rate, weight decay, and depth are chosen on validation data. Highlight baselines use AdamW with cosine learning-rate decay, batches of 512, and at most 100 epochs, with validation mAP and early-stopping patience of 10 epochs. Questionnaire baselines use Adam, 64-dimensional embeddings, and default batches of 4,096. They train for at most 100 epochs and select the checkpoint using validation NDCG@10 with the same patience. Replication should preserve the model-selection metric as well as the candidate protocol.

### 6.5 Released files, joins, and example

**Table 8. The 18 released tables or collections grouped by grain**

| Grain | File or collection | Use |
|---|---|---|
| Shared entities | author_profile.csv, user_id_set.csv | author_id links creator profiles and roles, and user_id identifies the viewer population |
| Live session | live_room_set.csv, live_room_meta.parquet | live_id identifies a broadcast, author_id identifies the streamer, and start_timestamp and end_timestamp define the historical active interval |
| Viewing and impression | live_interaction.csv, live_show.parquet | Viewing sessions include start and end times, source, autoplay, duration, and event counts. Impression rows include show_timestamp and no subsequent entry |
| Live events | live_comment.csv, live_like.csv, live_share.csv | Event timestamps align each interaction. Comment text is content; share status is is_share_success |
| Explicit feedback | live_questionnaire.csv | Link user_id, author_id, and live_stream_id to select_option and second_select_option |
| Live content features | live_emb_64.parquet, live_emb_128_ts/ | Room vectors use live_id. Segment vectors include live_stream_id, segment_id, and end timestamp in 18 Parquet shards |
| Short-video activity | photo_interaction.csv, photo_play.parquet | Aggregated behavior and event-level plays. Repeat views can generate multiple rows for the same user and video |
| Short-video entities and features | photo_id_set.csv, photo_meta.parquet, photo_tag.csv, photo_emb_128.parquet | photo_id connects metadata, four-level taxonomy, and the 128-dimensional embedding. author_id links to creator identity |

Suppose viewer 101 is shown room 7002 at 20:00:02 without entering, then enters room 7001 hosted by author 9001 at 20:00:10 and comments at 20:00:35. The first row is an impression without entry for 7002. To associate the comment with a viewing session in 7001, match viewer and room, then test whether the event time falls in the viewing interval. Matching IDs alone can duplicate comments across repeat visits. Avoid counting the same comment both as an event and as part of the session total.

If two segments of 7001 end at 20:00:30 and 20:00:50, only the first is available at 20:00:40. The authors use the previous retained segment's end as the next segment's start, and room start as the first boundary. Retained segments can have gaps in the original sequence. Reconstructing exact unobserved boundaries requires additional segmentation information. The questionnaire schema has no independent answer timestamp. State any rule used to position a matched answer in a play sequence, and treat a missing response as unobserved preference.

### 6.6 What the additional v2 evaluations show

**Table 9. Short-video ablation and full-candidate results**

| Comparison | Metric | Without signal | With signal | Relative change |
|---|---|---|---|---|
| MGCCDR without video vs. full model | Recall@10 | 0.0731 | 0.0817 | +11.76% |
| Same comparison | NDCG@10 | 0.1591 | 0.1795 | +12.82% |
| Same comparison | Recall@40 | 0.1669 | 0.1579 | -5.39% |
| FMLP-Rec vs. FMLP-Rec-M, full pool | NDCG@10 | 0.2787 | 0.3788 | - |
| SASRec vs. SASRec-M, full pool | NDCG@10 | 0.2641 | 0.3741 | - |

Adding short-video information to MGCCDR improves five of six reported metrics, including Recall@10 and NDCG@10, while Recall@40 drops. The ablation supports the contribution of the auxiliary domain at early ranks for this model. Retrieval at a larger cutoff can move in a different direction.

The full-pool questionnaire evaluation replaces 99 random alternatives with the full streamer candidate pool. The mean relative gains across six metrics are 11.87% for GRU4Rec-M, 43.14% for SASRec-M, and 36.84% for FMLP-Rec-M, relative to their respective backbones. FMLP-Rec-M leads the methods reported in the full-candidate table, whereas SASRec-M leads several sampled metrics. The two protocols should be interpreted separately. A live serving study would also need to restrict the candidate set to eligible and currently active streams.

### 6.7 Research designs enabled by the release

- **Online staytime or exit prediction.** Make the viewing session and prediction time explicit. Compare a log-only model with one that adds currently available content, and evaluate voluntary entry and autoplay separately.
- **Sources of cross-domain transfer.** Add same-user short-video history and then author or semantic links in separate steps. Stratify by creator overlap and user-history density and report multiple cutoffs.
- **Disagreement between behavior and stated preference.** Preserve the ordered questionnaire categories and examine whether long views coexist with requests to stop recommending a streamer. Test open-ended responses separately. Random delivery to eligible users does not ensure that voluntary respondents represent all eligible users.
- **Reproducibility.** Document split boundaries, candidate pools, missing vectors, segment gaps, and event-assignment rules. The public embeddings support reproducing experiments with the supplied representations. Re-extracting the same features is a separate task because the industrial encoder is unavailable. For field encodings and additional examples, see the [dataset report in Chinese](2026-KuaiLive-M3-dataset-report.md).

## 7. References

Guo, K., Qu, C., Cheng, J., Zhang, X., Wang, S., Zhang, X., Wang, X., Zhang, L., Hu, L., & Xu, J. (2026). KuaiLive-M3: A multi-modal, multi-domain, and multi-feedback dataset for live streaming recommendation. *arXiv preprint arXiv:2607.24862v2*. [arXiv v2](https://arxiv.org/abs/2607.24862v2)
