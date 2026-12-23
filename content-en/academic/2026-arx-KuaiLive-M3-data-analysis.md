---
title: "KuaiLive-M3 Dataset Analysis Report"
slug: kuailive-m3-data-analysis-report
type: academic
tags: [live-streaming|Live streaming, dataset|Dataset, data-analysis|Data analysis, multi-modal|Multimodal, cross-domain|Cross-domain, technical-report|Technical report]
date: 2026-12-23T00:00:00.000Z
visibility: public
status: published
summary: A systematic statistical analysis of the KuaiLive-M3 multimodal live-streaming and short-video recommendation dataset, covering 18 tables, 100 fields, 488,821,898 records, and 61.09 GB. Includes data quality checks, viewing and interaction, questionnaires and cross-domain behavior, live segment coverage, research questions and experimental design, plus a complete field dictionary and cross-table key verification.
authors: [Ke Guo, Changle Qu, Jiayaqi Cheng, Xiao Zhang, Shijun Wang, Xiaoyu Zhang, Xueliang Wang, Le Zhang, Lantao Hu, Jun Xu]
venue: Technical report
year: 2026
---

## Abstract

KuaiLive-M3 is a public multimodal recommendation dataset for live streaming and short videos released by Kuaishou. The observation window runs from March 4 to March 31, 2026. The research team randomly sampled 21,938 users who had at least one play record in each of the four weeks, collected their live viewing and interaction records, and further randomly sampled short-video interaction records.

Content vectors were extracted by multimodal models from visual frames, speech transcripts, and titles. Eligible viewers were randomly invited to complete a questionnaire about how frequently they would like the platform to recommend the current streamer. Records from the two business lines are linked through anonymized user and author IDs.

## Data scale

The dataset contains 18 tables and 100 fields, with 488,821,898 records and a total file size of 61.09 GB.

**Table 1 Scale of users, content, and behavioral records**

| Entity | Count | Behavioral record | Count |
| --- | ---: | --- | ---: |
| Users | 21,938 | Live views | 35,806,596 |
| Creators | 2,184,047 | Short-video plays | 111,329,814 |
| Live streams | 6,564,013 | Live likes | 49,540,590 |
| Short videos | 6,741,159 | Live comments | 8,281,923 |
| Live segments | 88,223,794 | Live questionnaires | 25,403 |

## Key findings

1. **Cross-domain users.** All users watched live streams. Of 21,912 users with short-video interactions, 20,824 had commented on or shared a live stream.
2. **Viewing duration.** After clicking into a live room, viewers stayed for 245.4 seconds on average; after swiping up, 30.5 seconds. Across all views, 45.43% lasted no more than 5 seconds.
3. **Segment coverage.** 99.06% of live streams have segment vectors. By view count, 71.90% of views can be matched to a same-stream segment that ended within the minute before entry. Widening the window to five minutes raises the match rate to 95.62%.
4. **Recommendation preference.** 21,729 users submitted 25,403 live questionnaires. "Notify me when the stream starts" was the first choice in 60.83%, and "Do not recommend again" in 11.15%.

## 1 Data sources and scale

### 1.1 File inventory

**Table 2 Record counts, field counts, and file sizes by table**

| File or directory | Rows | Fields | Size (MB) | Observations |
| --- | ---: | ---: | ---: | --- |
| `author_profile.csv` | 2,184,047 | 6 | 55.3 | Creator profile and identity flags |
| `user_id_set.csv` | 21,938 | 1 | 0.1 | Full user set |
| `live_comment.csv` | 8,281,923 | 5 | 499.3 | Individual comments |
| `live_questionnaire.csv` | 25,403 | 5 | 1.4 | Explicit feedback |
| `live_room_set.csv` | 6,564,013 | 1 | 51.4 | Full set of live streams |
| `live_show.parquet` | 92,530,214 | 4 | 820.9 | Cover impressions without entry |
| `live_like.csv` | 49,540,590 | 3 | 1,856.2 | Individual likes |
| `live_interaction.csv` | 35,806,596 | 20 | 4,566.0 | User viewing sessions |
| `live_share.csv` | 221,334 | 5 | 10.3 | Share events |
| `live_emb_64.parquet` | 6,502,107 | 2 | 1,557.6 | Room-level content vectors |
| `photo_id_set.csv` | 6,741,159 | 1 | 52.8 | Full set of short videos |
| `photo_interaction.csv` | 55,870,760 | 14 | 3,089.3 | Aggregated user-video behavior |
| `photo_meta.parquet` | 6,740,415 | 6 | 95.2 | Duration, titles, and text |
| `photo_tag.csv` | 6,175,147 | 5 | 281.5 | Four-level categories |
| `live_room_meta.parquet` | 6,564,013 | 6 | 237.8 | Start, end, and titles |
| `photo_play.parquet` | 111,329,814 | 10 | 2,270.8 | Individual plays and status changes |
| `photo_emb_128.parquet` | 5,498,631 | 2 | 2,621.6 | Short-video content vectors |
| `live_emb_128_ts/` | 88,223,794 | 4 | 43,020.1 | Time-stamped live segment vectors |
| **Total** | **488,821,898** | 100 | 61,087.6 | 35 data files |

The live segment vector table accounts for 18.05% of all records and 70.42% of storage.

#### Counts and field distributions across record types

![Counts of major entities and behavioral records (log scale on the horizontal axis)](assets/kuailive-m3-data-analysis-report/fig01_scale-en.png)

**Figure 1 Counts of major entities and behavioral records (log scale on the horizontal axis)**

![Field counts and business lines of the 18 data tables](assets/kuailive-m3-data-analysis-report/fig24_schema_overview-en.png)

**Figure 2 Field counts and business lines of the 18 data tables**

### 1.2 Who is covered by these data

The public [KuaiLive-M3](https://imgkkk574.github.io/KuaiLive-M3/) release places live streaming and short videos under the same set of anonymized users. M3 stands for multi-modal, multi-domain, and multi-feedback. Users and authors keep their own anonymized IDs in each business line, while live streams and videos are numbered separately; there is no unified `item_id`.

According to [Section 3 of the dataset paper](https://arxiv.org/html/2607.24862v1), the authors sampled at random from active users with at least one play in each week, and applied additional random sampling to short-video interactions. The local copy contains 18 tables, 100 fields, and about 61.09 GB. Viewing records span Beijing time from 2026-03-04 to 2026-03-31.

**Table 3 Coverage and units of observation for each record type**

| Record | Local scale | Notes when reading the table |
| --- | --- | --- |
| Live covers and views | 92,530,214 cover impressions without entry; 35,806,596 views | The same user can swipe past a cover and later enter the same stream |
| Room lifecycle | 6,564,013 streams | Start times are recorded; some streams lack an end time |
| Live content | 6,502,107 streams with segment vectors | Time-indexed, but sampling is not evenly spaced |
| Short-video plays | 111,329,814 plays | Event-ordered; some start or end timestamps are missing |
| Short-video content | 5,498,631 vectors | Can be joined with categories and video metadata |
| Explicit feedback | 25,403 questionnaires | Groups can be compared; response timestamps are missing |

Field definitions and sampling rules follow the [project field guide](https://imgkkk574.github.io/KuaiLive-M3/description/). The appendices list actual local values, field types, and table-by-table join results.

### 1.3 Units of observation

One entry through one exit counts as a viewing session. If the same user returns to the same live stream, the session count increases while the distinct user-stream pair remains one. Short videos likewise have two representations: one table records each play individually, and another aggregates valid plays by user, video, and date.

## 2 Data quality

### 2.1 How missing values affect analysis

**Table 4 Distribution of missing and special values**

| Table | Missing or special values | Impact on analysis |
| --- | --- | --- |
| Creator profile | 2,465 missing in gender and 2,465 in age band | Missing values are coded separately from explicit UNKNOWN |
| Live comments | 2 empty comment bodies | Keep the interaction event; exclude from text analysis |
| Live questionnaire | 67.58% of follow-up fields are empty | Follow-up visibility may depend on the first choice |
| Live streams | 26,888 streams lack end time and duration | Excluded from known-duration and cross-day counts |
| Live titles | 751,473 empty (11.45%) plus 2,190 whitespace-only titles | Strip whitespace before text extraction |
| Video metadata | 408,338 missing durations (6.06%) | All non-missing durations are positive |
| Video text | 84.98% empty cover titles; 99.90% empty video text | Text-only analysis loses most of the sample |
| Individual plays | 88,110 missing entry times; 115,431 missing exit times | Missing either endpoint prevents computing play duration |
| Live segments | All four columns non-null across 88,223,794 rows | Time boundaries and vector validity still require checks |

Finer category levels have more missing labels. From level 1 to level 4, UNKNOWN accounts for 0.0%, 20.686%, 65.477%, and 94.536% respectively. Comparisons of video categories below use level-1 tags and retain "Other".

### 2.2 Which duplicate records should be kept

- **Entity sets.** No duplicate primary keys were found for users, streams, videos, or creator profiles. Live metadata covers 6,564,013 distinct streams. Video metadata has 744 fewer rows than the full video set, and the category table covers 91.60% of videos.
- **Live interactions.** 249, 15, and 133,592 extra duplicate rows were detected in comments, shares, and likes respectively. Likes are compared by user, stream, and millisecond timestamp. Raw event counts retain these rows; distinct participant counts are deduplicated by user.
- **Users and videos.** Deduplicating the aggregate table by user and video removes 1,013,210 rows (1.81%). The same person rewatching on another day can also produce two rows. The table has no dates, so these rows cannot all be treated as duplicate reporting. No exactly duplicate questionnaires were found after column-by-column checks.
- **Live segments.** There are 88,223,794 distinct segment IDs across all shards. For the same stream and millisecond, 139 extra rows exist. Quality checks use segment IDs; temporal matching uses stream and timestamp.

#### Impact of missing foreign keys on samples

In the individual play table, 133 rows lack a creator ID, and 1,005,680 rows have a creator ID that does not match any profile. An inner join with the creator table drops these plays. When studying entry routes or play duration, keep the original records and flag missing profiles separately.

### 2.3 Logical conflicts and anomalies

#### Aggregated short-video behavior

**Table 5 Anomalies and co-occurring behaviors in the aggregate short-video table**

| Check | Rows | Share of aggregate table |
| --- | ---: | ---: |
| Completions exceed impressions | 738,544 | 1.32% |
| Zero impressions with positive completions, likes, or shares | 509,636 | 0.91% |
| Positive completions but zero play progress | 26,971 | 0.05% |
| Likes and unlikes both present | 162,566 | 0.29% |
| Follows and unfollows both present | 6,524 | 0.01% |
| Any negative counter | 0 | 0.00% |
| Comment-area dwell without direct comment or reply | 12,958,337 | 23.19% |
| Play progress outside [0, 1] | 0 | 0.00% |

These checks can overlap. Users may browse comments without posting, or like and then unlike. When analyzing impression conversion, check records where the numerator exceeds the denominator or the denominator is zero, and estimate results both with and without them.

![Anomalies and consistency checks in behavioral records](assets/kuailive-m3-data-analysis-report/fig14_quality-en.png)

**Figure 3 Anomalies and consistency checks in behavioral records**

#### Live sessions and individual likes

The impression, viewing, and like tables contain no nulls. Across all 35,806,596 sessions, exit minus entry matches the recorded duration exactly. There are 0 non-positive durations and 0 rows whose Beijing date disagrees with `p_date`.

Deduplicated by user and stream, the session table has 734,789 pairs with likes and the detail table has 758,259, with 734,185 in common. However, the sum of within-session like counts is 198,698,426, **4.01 times** the 49,540,590 detail rows. The 0.27% duplicate rows in the detail table cannot explain this gap. Whether counts accumulate across sessions remains to be verified; the detail table is used for like timing.

#### Play and segment timestamps

There are 95 negative-duration plays and one entry time earlier than 2000. In the segment table, 2,408,747 rows fall after the recorded stream end. Section 3.5 gives the temporal filters and their effect on stream coverage.

### 2.4 Vector quality

**Table 6 Dimensions, coverage, and norms of the three content vector sets**

| Content table | Dimensions | Vectors | Coverage of full set | Median norm |
| --- | ---: | ---: | ---: | ---: |
| `live_emb_64` | 64 | 6,502,107 | 99.06% | 0.865 |
| `photo_emb_128` | 128 | 5,498,631 | 81.57% | 1.000 |
| `live_emb_128_ts` | 128 | 88,223,794 | 99.06% | 77.471 |

For the 64-dimensional room vectors, the 1st and 99th percentiles of the norm are 0.6497 and 0.9920, with the middle half between 0.802 and 0.912. There are no duplicate streams and all components are finite. Room vectors and segment vectors cover exactly the same set of streams. Room vectors serve whole-stream retrieval and clustering, but cannot distinguish different time periods within a stream.

![Distribution of L2 norms of room vectors](assets/kuailive-m3-data-analysis-report/fig12_embedding_norm-en.png)

**Figure 4 Distribution of L2 norms of room vectors**

Short-video vectors contain no duplicate video IDs, and all components are finite. In single precision, the maximum deviation of the norm from 1 is 1.8e-07. Standard deviations across dimensions range from 0.049 to 0.090.

![Mean and standard deviation of each short-video vector dimension](assets/kuailive-m3-data-analysis-report/fig29_video_emb-en.png)

**Figure 5 Mean and standard deviation of each short-video vector dimension**

**Live segment vectors.** A full check found no dimension errors, zero norms, or non-finite components. The 1st, 25th, 50th, 75th, and 99th percentiles of the norm are 58.553, 70.700, 77.471, 84.449, and 105.154. Before comparing segments, apply L2 normalization row by row and then compute cosine similarity.

## 3 Viewing and interaction

### 3.1 Creators and live comments

#### 3.1.1 Which authors do both live streaming and short videos

Of 2,184,047 authors, 99.52% publish short videos and 72.70% have a live-streaming identity. Every author holds at least one identity, so 1,577,269 hold both. Follower counts between 1,000 and 10,000 account for 39.18%, and below 1,000 for 31.44%; together these two bands make up 70.62%.

Women make up 54.97% of authors and men 44.80%. The 31–40 age group is the largest at 644,838 authors (29.52%). Beyond missing values, gender and age are explicitly labeled UNKNOWN for 2,626 and 2,799 authors respectively.

![Shares of authors by gender, age, and follower scale](assets/kuailive-m3-data-analysis-report/fig02_author_profile-en.png)

**Figure 6 Shares of authors by gender, age, and follower scale**

#### 3.1.2 Peak hours for comments and shares

Converting comment Unix millisecond timestamps to Beijing time gives a comment peak at 21:00 with 1,043,233 comments. Shares are aggregated by raw clock time and peak at 12:00 with 24,421 shares. Because the time zone of share timestamps has not been confirmed, no inference is drawn about the relative timing of the two interaction types.

![Hourly counts of live comments and shares](assets/kuailive-m3-data-analysis-report/fig03_hourly-en.png)

**Figure 7 Hourly counts of live comments and shares**

#### 3.1.3 Comment text

The median length of the 8,281,923 comments is only 4 characters. 24.13% contain emoji or hashtag markers, and 10.28% contain only markers. If cleaning strips everything inside square brackets, the latter group becomes empty.

There are 87,830 comments ending with three ASCII periods (1.06%), of which 87,180 are exactly at the sample maximum length of 43 characters. This pattern suggests text truncation, so trailing ellipses may not be authored by users.

![Comment length and emoji markers](assets/kuailive-m3-data-analysis-report/fig04_comment_text-en.png)

**Figure 8 Comment length and emoji markers**

### 3.2 Short-video playback and interaction

#### 3.2.1 Half-watched and completed plays

Counting row by row in the aggregate table, 19,478,824 rows have average progress equal to 1 (34.86%). Progress between 50% and 55% accounts for 4.55%, with the adjacent bins at 2.81% and 2.74%. Because each row may combine multiple plays, these shares cannot show that users habitually swipe away halfway.

![Distribution of short-video play progress](assets/kuailive-m3-data-analysis-report/fig05_play_progress-en.png)

**Figure 9 Distribution of short-video play progress**

#### Interactions per hundred impressions

The aggregate table records 58,280,434 impressions. Per 100 impressions there are 37.77 completions, 4.61 likes, 0.74 comments, 0.53 shares, and 0.27 follows. Behaviors can overlap; all items use impressions as the denominator.

![Short-video interactions normalized by impressions](assets/kuailive-m3-data-analysis-report/fig06_funnel-en.png)

**Figure 10 Short-video interactions normalized by impressions**

#### User activity

The 21,912 users leave 2,549.8 aggregate rows on average, with a median of 1,836.5 and a maximum of 19,357. The top 2,192 users (about 10%) contribute 31.84% of rows. Mean impressions per user are 2,659.7 and mean likes 122.7, while half of users like no more than 18 times.

Per 100 likes there are 7.51 unlikes, and per 100 follows there are 8.95 unfollows. The two actions may occur on different dates, so this ratio cannot be read as the probability that a given like or follow was withdrawn.

![Number of short-video interaction rows per user](assets/kuailive-m3-data-analysis-report/fig16_user_activity-en.png)

**Figure 11 Number of short-video interaction rows per user**

#### 3.2.2 Categories, duration, and engagement

The three most-impressed level-1 categories are celebrity entertainment (4.492 million), film/TV/variety (4.276 million), and Other (3.906 million). By completion rate, the top three are livelihood news (60.40%), astrology and fortune-telling (60.01%), and current affairs (49.97%), while the bottom three from lowest to highest are film/TV/variety (25.06%), beauty (25.16%), and food (27.09%). Comedy and selfies reach 48.07% and 44.32% respectively.

![Top 15 level-1 categories by impressions and their completion rates](assets/kuailive-m3-data-analysis-report/fig07_category-en.png)

**Figure 12 Top 15 level-1 categories by impressions and their completion rates**

Among videos with duration recorded, the median duration is 56.47 seconds. Restricting to videos with category labels, the 3–5 s, 5–10 s, and 10–15 s groups have completion rates of 98.63%, 91.85%, and 68.83% respectively. In the 30–60 s group, the completion rate drops to 37.86%.

The last duration bin includes videos of exactly 600 seconds and has a completion rate of 7.50%. Considering only videos strictly longer than 600 seconds gives 7.50% with labels and 7.47% with unlabeled videos included. When comparing categories, videos of similar duration should be grouped together first.

![Video duration, video count, and completion rate](assets/kuailive-m3-data-analysis-report/fig08_duration-en.png)

**Figure 13 Video duration, video count, and completion rate**

#### 3.2.3 Short-video content vectors

1,242,528 videos lack vectors, or 18.43% of the full set. Vector-only retrieval excludes these videos before recommendation even begins. Category recall can recover the labeled subset, whose performance can be measured separately.

#### 3.2.4 Event-level plays and entry differences

21,936 users played 6,741,159 videos by 1,310,540 authors. Of 111,329,814 plays, 22,188,517 are marked complete (**19.93%**). The aggregate table includes only valid plays and gives **37.77%** when completions are divided by impressions. The two tables differ in both selected records and denominators.

Auto-play has the highest completion rate (26.28%). Swipe-up accounts for 72.70% of all plays and click for 15.27%. The click group's new-like rate is 2.31 times that of the swipe-up group, and its new-follow rate is 2.23 times. However, the click group also has a higher share of plays where the author was already followed.

**Table 7 Completion, likes, and follows by short-video entry route**

| Entry | Plays | Completion rate | New-like rate | Already followed before play | New-follow rate |
| --- | ---: | ---: | ---: | ---: | ---: |
| SLIDE_UP_ENTER | 80,939,879 | 19.480% | 2.341% | 8.308% | 0.137% |
| CLICK_ENTER | 16,997,790 | 21.478% | 5.419% | 24.225% | 0.305% |
| SLIDE_DOWN_ENTER | 6,621,234 | 16.165% | 2.863% | 15.238% | 0.273% |
| AUTO_ENTER | 5,615,594 | 26.279% | 2.213% | 19.818% | 0.131% |
| UNKNOWN | 1,155,317 | 19.430% | 1.002% | 0.111% | 2.794% |

![Play entry and completion rate](assets/kuailive-m3-data-analysis-report/fig27_play_entry-en.png)

**Figure 14 Play entry and completion rate**

A new follow means not followed before the play and followed after it, with the denominator being all plays through that entry. The project [field guide](https://imgkkk574.github.io/KuaiLive-M3/description/) gives the usual positive-example rule for individual plays: progress computed from play start/end times and video duration reaches 10%. The progress figure above uses that value only as a reference.

#### How long does a single play last

Compute exit minus entry row by row. Among 111,210,847 plays with both endpoints and non-negative duration, the median duration is **8.818 seconds**, and 35,524,486 of them (31.94%) last less than 3 seconds.

After excluding records of one hour or longer, 110,934,416 plays remain. Within this range, the mean duration is 42.77 seconds and 32.02% last under 3 seconds.

**Table 8 Distribution of short-video play durations under one hour**

| Duration | Plays | Share | Duration | Plays | Share | Duration | Plays | Share |
| --- | ---: | ---: | --- | ---: | ---: | --- | ---: | ---: |
| 0-3s | 35,524,486 | 32.02% | 10-20s | 15,534,165 | 14.00% | 1-2min | 8,130,055 | 7.33% |
| 3-5s | 9,452,421 | 8.52% | 20-30s | 8,568,530 | 7.72% | 2-5min | 5,235,288 | 4.72% |
| 5-10s | 13,309,981 | 12.00% | 30-60s | 12,639,831 | 11.39% | 5-60min | 2,539,659 | 2.29% |

#### Likes and follows before and after plays

**Table 9 Like status codes and frequencies in individual plays**

| Like status code | Tentative meaning used here | Plays | Share of all plays |
| --- | --- | ---: | ---: |
| 1 | New like | 3,140,899 | 2.821% |
| 2 | Unlike | 65,435 | 0.059% |
| 3 | Never liked | 106,703,391 | 95.844% |
| 4 | Still liked | 1,420,089 | 1.276% |

The field guide does not list the mapping from integers to states. Under the tentative mapping above, the unlike-to-new-like ratio is 2.08%. The aggregate table gives 7.51%; the two cannot substitute for each other.

![Like status and new follows](assets/kuailive-m3-data-analysis-report/fig28_play_like_follow-en.png)

**Figure 15 Like status and new follows**

The author was already followed before 12,964,957 plays (11.65%) and after 13,163,835 plays (11.82%). Of these, 220,355 changed from not followed to followed and 21,477 changed in the opposite direction. The difference, 198,878, exactly matches the change in already-followed records before and after plays, raising the followed share by 0.18 percentage points.

### 3.3 Questionnaires and cross-domain behavior

#### 3.3.1 How users want the platform to recommend a streamer

21,729 users submitted 25,403 questionnaires. Looking at the first choice of each response, "Notify me when the stream starts" accounts for 60.83%, "Recommend moderately" 14.28%, "Tip" 13.74%, and "Do not recommend again" 11.15%. User counts in the table below are deduplicated within each option.

![Distribution of first choices and follow-up response rates](assets/kuailive-m3-data-analysis-report/fig09_questionnaire-en.png)

**Figure 16 Distribution of first choices and follow-up response rates**

**Table 10 First choices, follow-up rates, and short-video behavior**

| First choice | Responses | Follow-up filled | Users | Interaction rows per user | Impressions per user | Likes per user | Completion rate |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| Notify at start | 15,453 | 24.68% | 13,595 | 2,423.1 | 2,544.36 | 125.44 | 36.95% |
| Recommend moderately | 3,627 | 7.33% | 3,385 | 2,800.6 | 2,915.25 | 136.60 | 36.86% |
| Tip | 3,491 | 100.00% | 2,972 | 2,872.9 | 2,926.78 | 144.41 | 41.71% |
| Do not recommend again | 2,832 | 23.52% | 2,614 | 2,625.7 | 2,761.05 | 78.85 | 37.44% |

![Short-video impressions per user across questionnaire groups](assets/kuailive-m3-data-analysis-report/fig15_question_behavior-en.png)

**Figure 17 Short-video impressions per user across questionnaire groups**

Every response in the "Tip" group has follow-up content, and this group also has the highest likes per user in short videos. The questionnaire may display different follow-up questions by option, so response rates cannot show which group is more willing to answer.

Short-video behavior is joined by user ID, with zero for users without records. One person can give different ratings to different streams, so group sizes cannot be added. Completion rate is total completions divided by total impressions within each group.

#### 3.3.2 Cross-domain overlap and coverage

All 21,938 users have live viewing records. Narrowing live participation to comments or shares leaves 20,850 users, of whom 20,824 also appear in aggregate short-video interactions; the intersection is 94.92% of the union of the two groups.

**Table 11 Intersections among live, short-video, and questionnaire users**

| Group A | Group B | Intersection | Share of A | Share of union |
| --- | --- | ---: | ---: | ---: |
| All users | Commented or shared | 20,850 | 95.04% | 95.04% |
| All users | Questionnaire respondents | 21,729 | 99.05% | 99.05% |
| All users | Short-video interaction users | 21,912 | 99.88% | 99.88% |
| Commented or shared | Questionnaire respondents | 20,654 | 99.06% | 94.20% |
| Commented or shared | Short-video interaction users | 20,824 | 99.88% | 94.92% |
| Questionnaire respondents | Short-video interaction users | 21,706 | 99.89% | 98.96% |

![User overlap (intersection over union, i.e. Jaccard coefficient)](assets/kuailive-m3-data-analysis-report/fig10_overlap-en.png)

**Figure 18 User overlap (intersection over union, i.e. Jaccard coefficient)**

At the stream level, 668,995 streams have comments (10.19%), 77,272 have shares (1.18%), and 6,502,107 have vectors (99.06%). Of 221,334 share records, 96.25% are successful shares.

![Live stream coverage and share success rate](assets/kuailive-m3-data-analysis-report/fig11_coverage-en.png)

**Figure 19 Live stream coverage and share success rate**

Only behaviors of sampled users are recorded. A stream absent from the comment table merely means these users left no visible comment.

#### Author identity and behavior in both domains

**Table 12 Matching creator profiles with actual publishing records**

| Observed in | Distinct authors | Matched profiles | Identity flag = 1 among matched |
| --- | ---: | ---: | ---: |
| Live comments | 181,263 | 181,263 | 100.00% |
| Short-video metadata | 1,311,011 | 1,309,280 | 100.00% |

![Video completion rate by creator gender, age, and follower scale](assets/kuailive-m3-data-analysis-report/fig13_author_engagement-en.png)

**Figure 20 Video completion rate by creator gender, age, and follower scale**

Matched live-streaming hosts and short-video authors all carry the corresponding identity flags. Whether an author publishes in both domains and whether a given user encountered that author in both domains are two different questions. Cross-domain validation further requires restricting to the same user–author pair and reconstructing the order of exposure in time.

### 3.4 Live viewing and interaction

#### 3.4.1 Why the same viewer appears in both the impression and viewing tables

92,530,214 impression records correspond to 41,691,227 distinct user–stream pairs. 17,579,293 of these pairs also appear in the viewing table, an overlap of **42.17%**. Among them, 735,589 also appear in the like detail table, or 4.18% of the overlapping pairs.

![Overlap of user–stream pairs across the three tables](assets/kuailive-m3-data-analysis-report/fig15_live_funnel-en.png)

**Figure 21 Overlap of user–stream pairs across the three tables**

Requiring impressions and likes to co-occur gives 743,758 pairs, or 1.78% of all impression pairs. By the [project definition](https://imgkkk574.github.io/KuaiLive-M3/description/), `live_show` records only impressions where the cover was seen without entering. A viewer may have entered the same stream at another moment, or viewed first and swiped away later. **42.17% measures table overlap and cannot be used to compute a click-through rate.**

#### 3.4.2 Traffic sources and entry actions

Among 21 sources, the Following page accounts for 55.72%, the featured recommendation feed 16.70%, and the discovery feed 9.76%. By follow status, 61.10% of sessions occur when the streamer is already followed at entry and 61.61% at exit. Already-followed streamers are also reached from other pages.

![Ten entry sources with the most viewing sessions](assets/kuailive-m3-data-analysis-report/fig16_entry_source-en.png)

**Figure 22 Ten entry sources with the most viewing sessions**

There are 8 entry actions. Swipe-up accounts for 52.96% and click for 36.37%. Even within the same Following page, clicking into a live room and swiping into one are two distinct entry behaviors.

![Distribution of entry actions across viewing sessions](assets/kuailive-m3-data-analysis-report/fig17_entry_action-en.png)

**Figure 23 Distribution of entry actions across viewing sessions**

#### Mean viewing duration and engagement by entry

**Table 13 Viewing duration and engagement rates by live entry action**

| Entry action | Sessions | Mean seconds | Liked | Commented | Gifts | Followed |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| SLIDE_UP_ENTER | 18,963,902 | 30.5 | 0.88% | 0.97% | 0.15% | 0.36% |
| CLICK_ENTER | 13,023,223 | 245.4 | 6.94% | 8.66% | 2.19% | 1.05% |
| SLIDE_DOWN_ENTER | 2,455,227 | 127.8 | 6.20% | 4.62% | 0.74% | 0.44% |
| OTHER | 591,721 | 107.8 | 2.69% | 4.09% | 1.10% | 2.01% |
| UNKNOWN | 465,230 | 71.4 | 0.27% | 0.41% | 0.07% | 0.19% |
| SCHEMA_ENTER | 169,418 | 195.2 | 10.00% | 13.85% | 3.99% | 4.80% |
| AUTO_ENTER | 108,846 | 597.4 | 2.83% | 3.82% | 0.75% | 0.97% |
| RETURE_REFER_LIVE | 29,029 | 247.7 | 18.93% | 10.43% | 3.08% | 0.34% |

The click group's mean viewing duration is 8.1 times that of the swipe-up group, and its liked-session share is 7.9 times. Auto-enter accounts for only 0.30% of all sessions.

![Mean viewing duration and liked-session share by major source](assets/kuailive-m3-data-analysis-report/fig23_source_quality-en.png)

**Figure 24 Mean viewing duration and liked-session share by major source**

#### How source differences affect recommendation evaluation

Viewers entering from a personal homepage watch 235.26 seconds on average, with 10.75% of sessions liked. Viewers entering from the live square (`live_square`) watch only 13.90 seconds, with 0.29% liked. The Following page and featured recommendation feed also differ by 102.2 seconds in mean viewing duration.

When comparing two recommendation models, report viewing duration, engagement rates, and sample size separately by entry source, then aggregate with identical entry weights. For sources with few sessions, report sample sizes to avoid ranking based on a single proportion.

#### 3.4.3 Viewing duration and engagement depth

A single view lasts 119.8 seconds on average, and 45.43% of sessions last under 5 seconds. The mean is influenced by a small number of long sessions, so engagement is compared further across duration groups.

![Distribution of single live viewing durations](assets/kuailive-m3-data-analysis-report/fig18_play_duration-en.png)

**Figure 25 Distribution of single live viewing durations**

![Engagement shares by viewing duration group](assets/kuailive-m3-data-analysis-report/fig19_duration_engagement-en.png)

**Figure 26 Engagement shares by viewing duration group**

Among sessions under 5 seconds, 0.36% have likes and 0.04% have comments. Among sessions of at least 30 minutes, the corresponding shares are 26.00% and 33.50%. Longer viewing also provides more time in which interaction can occur. Compare within a uniform first-30-seconds window, or compute event density per accumulated viewing minute.

Follows behave differently. The liked shares are 5.37% in the 30–60 s group and 13.39% in the 3–10 min group. The share of sessions with a follow peaks at 1.79% in the 3–10 min group and drops to 1.28% at 30 minutes and above. From the shortest to the longest group, the gift share rises from 0.01% to 12.25%.

Bins include their lower bound and exclude their upper bound. The 1,607 sessions of exactly 5 seconds are counted in the second group here and in "no more than 5 seconds" in Section 3.5.

#### 3.4.4 Peak evening hours

In Beijing time, non-entry impressions, viewing entries, and individual likes peak at 21:00 (8.47%), 21:00 (9.21%), and 20:00 (12.15%) respectively. Percentages give each hour's share of that event type. Impressions and entries are lowest between 4:00 and 5:00, while likes bottom out one hour earlier.

![Beijing-time distribution of impressions, entries, and likes](assets/kuailive-m3-data-analysis-report/fig20_live_hour-en.png)

**Figure 27 Beijing-time distribution of impressions, entries, and likes**

#### 3.4.5 Impressions and viewing frequency

![Ratio of sessions to impressions by cumulative user impressions](assets/kuailive-m3-data-analysis-report/fig21_exposure_entry-en.png)

**Figure 28 Ratio of sessions to impressions by cumulative user impressions**

17,184 users (78.33%) receive more than 1,000 cumulative impressions. Per 100 non-entry impressions, the 11–30 group has 72.3 views, the 31–100 group 50.1, the 101–1,000 group 33.8, and the above-1,000 group 38.8.

The 4–10 group contains only 2 users with 13 impressions and 27 views. The two record types are counted separately, so the ratio can exceed 100%. This figure alone cannot show whether viewers lose interest from repeated cover impressions.

#### 3.4.6 How much live streaming do "Do not recommend again" users watch

**Table 14 Live viewing and interaction by questionnaire first choice**

| First choice | Users in group | Sessions per user | Live minutes per user | Liked | Commented | Shared |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Notify at start | 13,595 | 1,667.8 | 3,564.2 | 3.96% | 4.30% | 0.31% |
| Recommend moderately | 3,385 | 1,599.4 | 2,689.3 | 3.03% | 3.79% | 0.23% |
| Tip | 2,972 | 1,355.5 | 2,856.7 | 3.79% | 5.36% | 0.27% |
| Do not recommend again | 2,614 | 2,136.3 | 3,635.0 | 2.25% | 3.29% | 0.15% |

![Viewing intensity and engagement intensity by questionnaire group](assets/kuailive-m3-data-analysis-report/fig22_survey_live-en.png)

**Figure 29 Viewing intensity and engagement intensity by questionnaire group**

The "Do not recommend again" group has the most sessions per user (2,136.3) but the lowest shares of liked and shared sessions (2.25% and 0.15%). The "Tip" group has the fewest sessions per user (1,355.5) but the highest share of commented sessions (5.36%).

The questionnaire asks about a specific live stream, whereas the table covers all live streams a user watched over four weeks. Frequent viewers also encounter streamers they dislike. Because one user can belong to multiple groups and responses lack timestamps, behavior before and after answering cannot be separated here.

#### Short-video completion rates for the same users

**Table 15 Short-video completion rates computed by user and by impression**

| Option | Users with impressions | Mean of per-user completion rates | Group completions ÷ group impressions |
| --- | ---: | ---: | ---: |
| Notify at start | 13,571 | 40.12% | 36.95% |
| Recommend moderately | 3,384 | 39.28% | 36.86% |
| Tip | 2,971 | 47.10% | 41.71% |
| Do not recommend again | 2,610 | 38.91% | 37.44% |

The left column gives each user with impressions one vote. The right column follows Section 3.3 and gives more weight to users with more impressions. Under both calculations the "Tip" group has the highest completion rate, while the order of the other three groups changes.

#### 3.4.7 How long does a live stream last

The earliest stream started at 18:24 UTC on 2026-02-24, before the start of viewing records. 26,888 streams (0.41%) had not ended when recorded. For the remaining 6,537,125 streams, end minus start matches the recorded duration exactly, with a median of 2.07 hours and the middle half between 1.14 and 3.44 hours. 83,653 streams (1.28%) exceed 24 hours.

Even a half-hour stream can cross midnight. In Beijing time, 919,961 streams with known start and end times cross a date boundary (14.07%); in UTC, 674,420 do (10.32%).

![Start times and known duration distribution](assets/kuailive-m3-data-analysis-report/fig26_room_lifecycle-en.png)

**Figure 30 Start times and known duration distribution**

Among streams with known duration, 2–5 hours account for 39.27% and 1–2 hours for 27.34%. Across 1,061,343 hosts, the mean is 6.18 streams, the median 2, the 90th percentile 17, and the maximum 477.

![Hourly comparison of short-video plays and live stream starts](assets/kuailive-m3-data-analysis-report/fig30_new_hourly-en.png)

**Figure 31 Hourly comparison of short-video plays and live stream starts**

Hours in both figures follow the original UTC clock; add 8 hours for Beijing time. The two curves in the second figure represent play events and newly started streams on different vertical scales. The number of starts also does not directly equal the number of streams live at that moment.

### 3.5 Live segments and viewing time

#### 3.5.1 From segments to time points

According to the [field guide](https://imgkkk574.github.io/KuaiLive-M3/description/), segments vary in length and their timestamp is the **moment the segment ends**; only segments with viewers are retained. Records cover 1,048,738 hosts and 6,502,107 streams from 2026-03-03 23:59:57.271 to 2026-03-31 23:59:59.972 in Beijing time. Streams with segments average 13.57 segments, with a median of 6 and a maximum of 9,565.

**Table 16 Temporal filtering and same-instant merging of live segments**

| Processing stage | Records | Streams | Rule |
| --- | ---: | ---: | --- |
| Raw segments | 88,223,794 | 6,502,107 | Merge all shards and verify segment ID uniqueness |
| Boundary check | 85,815,047 | 6,489,828 | Retain rows with unknown end boundary |
| Merge same stream and instant | 85,814,908 | 6,489,828 | Keep the smallest numeric segment ID per millisecond |
| Build adjacent same-stream pairs | 79,325,080 pairs | 6,397,193 | n−1 pairs for a stream with n distinct time points |

**Time boundaries.** No segment falls before a stream start. Among rows with known end times, 2,408,747 (2.74%) occur after the stream end, spanning 2,206,086 streams. The median overrun is 12.94 minutes, and 1,919,853 rows exceed 30 seconds. Available fields cannot determine whether the offset comes from sampling, processing, or log writing.

26,467 streams without an end time have 395,329 segments, which are retained in the main analysis. If only rows with complete boundaries inside the stream are used, 85,419,718 rows remain before same-instant merging.

#### Stream duration and segment coverage

**Table 17 Segment coverage by live stream duration**

| Duration (min) | All streams | Streams with segments | Raw coverage | Median segments |
| --- | ---: | ---: | ---: | ---: |
| <30 | 566,992 | 541,529 | 95.51% | 4 |
| 30-60 | 769,622 | 765,048 | 99.41% | 4 |
| 60-120 | 1,787,288 | 1,779,954 | 99.59% | 5 |
| 120-300 | 2,567,485 | 2,557,859 | 99.63% | 6 |
| 300+ | 845,738 | 831,250 | 98.29% | 6 |
| Unknown | 26,888 | 26,467 | 98.43% | 6 |

Bins include their lower bound and exclude their upper bound; median segment counts include only streams with segments. Raw coverage asks whether a stream has any segment at all. Evaluating whether content features are available before a user action requires adding time conditions to the match.

#### 3.5.2 How recent is the content available before a user action?

For each event at time t, find the latest segment in the same stream that ended before t. With a lookback of w seconds, the window is [t−w, t). The denominator for each row is all events in that table, including uncovered streams and raw duplicate rows.

**Table 18 Same-stream segment coverage under different lookback windows**

| Event | Total rows | Prior 5 s | Prior 30 s | Prior 1 min | Prior 5 min | Any prior |
| --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Viewing entry | 35,806,596 | 6.94% | 39.90% | 71.90% | 95.62% | 97.50% |
| Impression | 92,530,214 | 4.12% | 23.74% | 42.96% | 64.45% | 97.87% |
| Individual like | 49,540,590 | 5.75% | 33.10% | 59.87% | 84.80% | 98.12% |
| Comment | 8,281,923 | 6.38% | 36.35% | 64.37% | 90.03% | 98.30% |

![Same-stream segment coverage before impressions, entries, likes, and comments](assets/kuailive-m3-data-analysis-report/fig31_segment_coverage-en.png)

**Figure 32 Same-stream segment coverage before impressions, entries, likes, and comments**

A one-minute lookback before entry matches 25,745,512 sessions. Extending the window to five minutes adds 8,492,832 matches, but the added matches correspond to content further from the entry moment.

#### If only records with recent segments are kept

A one-minute lookback before impressions matches 39,750,296 rows, **28.94 percentage points lower** than viewing entries. If impressions and entries without recent vectors are dropped, the retained share of entries becomes higher. This changes the estimated relationship between impressions and entries.

Keep flags such as whether a match exists, seconds to the nearest prior time point, and the count of historical segments for all samples, and report prediction performance separately for samples with and without recent segments. A timestamp only proves that a record exists; it cannot guarantee that the vector was generated or actually available to the online model.

#### Short-stay viewers are the easiest to miss

Take entry as the start and exit as the end. A segment ending within this interval counts as a match, excluding one ending exactly at exit. Of all 35,806,596 sessions, 9,857,629 meet this condition (**27.53%**), and 7,220,590 of them also have a segment ending in the minute before entry. A viewer may enter midway through a segment, so this cannot establish that they saw the entire segment.

![Coverage before entry versus during viewing by viewing duration](assets/kuailive-m3-data-analysis-report/fig33_segment_session-en.png)

**Figure 33 Coverage before entry versus during viewing by viewing duration**

**Table 19 Segment matching by viewing duration**

| Viewing duration | Sessions | Segment during | During coverage | Prior 1 min coverage | Both windows |
| --- | ---: | ---: | ---: | ---: | ---: |
| Up to 5 s | 16,268,641 | 457,325 | 2.81% | 71.60% | 1.62% |
| 5 to 30 s | 10,136,822 | 1,764,962 | 17.41% | 72.69% | 12.57% |
| 30 to 60 s | 2,625,173 | 1,447,566 | 55.14% | 72.52% | 43.23% |
| 1 to 5 min | 4,105,447 | 3,547,853 | 86.42% | 71.73% | 65.07% |
| Over 5 min | 2,670,513 | 2,639,923 | 98.85% | 70.42% | 70.27% |

Duration bins exclude their lower bound and include their upper bound. The pre-entry lookback and the actual viewing interval do not overlap, so both conditions can hold simultaneously.

**Effect on sample composition.** Sessions up to 5 seconds make up 45.43% of all views but only 4.64% of sessions with an in-view segment. Sessions over 5 minutes rise from 7.46% to 26.78%. Requiring an in-session segment makes observed mean viewing duration depend on the filtering rule.

Entry decisions should be analyzed using pre-entry information. For in-viewing interaction, fix the prediction time at 30 seconds after entry, restrict to sessions still active at that point, and state clearly that conclusions apply only to that group.

#### 3.5.3 Time interval and within-stream content similarity

Sorting retained time points within each stream gives a median adjacent interval of 64.66 seconds, with the 25th and 75th percentiles at 57.92 and 215.44 seconds. Adjacent intervals vary widely, so defining history by a fixed number of segments yields different actual lookback times.

![Cosine similarity between adjacent segment pairs in the same stream](assets/kuailive-m3-data-analysis-report/fig34_segment_similarity-en.png)

**Figure 34 Cosine similarity between adjacent segment pairs in the same stream**

**Table 20 Cosine similarity of adjacent segments by time interval**

| Adjacent interval (min) | Pairs | Streams | Pair-weighted | Stream-weighted |
| --- | ---: | ---: | ---: | ---: |
| <1 | 27,493,508 | 3,121,205 | 0.7168 | 0.7207 |
| 1-3 | 28,402,142 | 4,477,189 | 0.7096 | 0.7098 |
| 3-5 | 6,007,206 | 2,565,452 | 0.6785 | 0.6739 |
| 5-10 | 4,132,260 | 2,322,334 | 0.6333 | 0.6313 |
| 10-30 | 5,696,438 | 3,277,088 | 0.5984 | 0.5922 |
| 30+ | 7,593,526 | 4,555,775 | 0.5836 | 0.5590 |

Bins include their lower bound and exclude their upper bound. Pair-weighted means average all adjacent pairs directly. Stream-weighted means average within each stream and interval bin first, then average across streams. One stream can appear in multiple interval bins.

#### Comparison within the same streams

**2,258,683 streams** contain both adjacent pairs under one minute and adjacent pairs of at least 30 minutes. Restricting to these streams, the stream-weighted mean similarities are **0.730 and 0.547**, a gap of 0.183 in favor of short intervals. In 80.88% of these streams, the short-interval mean is higher.

Within the same stream, segments closer in time tend to be more similar. When using the most recent segments to represent current content, keep their individual ages as well. This comparison does not remove the influence of sampling frequency, nor does it test whether content changes make viewers leave.

## 4 What questions can these data answer

**Table 21 Research questions and their data requirements**

| ID | Research question | Core data | Feasibility and limitations |
| --- | --- | --- | --- |
| Q1 | Can short-video preferences transfer to live-streamer recommendation? | Short-video interactions, views, creator profiles | Both domains share users; actual author overlap must be checked |
| Q2 | Can recent segments predict subsequent interaction peaks? | Live segments, views, likes, comments | Time points exist, but no human highlight labels |
| Q3 | Can recommendation preference improve streamer ranking? | Questionnaires and viewing sessions | Groups can be compared; response times are missing |
| Q4 | How do completion and sharing vary by category and duration? | Categories, duration, aggregate interactions | Some videos lack duration |
| Q5 | Can early shares predict later viewing? | Shares, comments, and viewing times | Shares cover relatively few streams |
| Q6 | How does activity grouping affect user coverage? | Full user set and behavior tables | Differences can be described within the sample |
| Q7 | Are author identity flags consistent with actual behavior? | Creator profiles, video and stream metadata | Some authors have no matched profile |
| Q8 | Can comments predict subsequent retention? | Comment text and viewing sessions | Some comments may be truncated |
| Q9 | Which users return after swiping past a cover? | Cover impressions and views | Ordering exists, but no per-impression attribution |
| Q10 | How does entry channel affect ranking evaluation? | Sources, actions, viewing, and interaction | Sources correlate with user intent |
| Q11 | Can recent plays improve live preference prediction? | Individual plays, views, and content vectors | Ordering exists; some start/end times are missing |
| Q12 | How are start time and elapsed duration associated with retention? | Room lifecycle and viewing | Some streams lack an end time |
| Q13 | Can content vectors improve cold start? | Video vectors, plays, and profiles | Some videos lack vectors |
| Q14 | How do likes and follows differ after clicks versus swipes? | Individual plays and follow status | Like status codes need verification |

#### Uses of live segment vectors in recommendation research

Live segment vectors can identify highlight segments (Q2) and describe the content present before a viewer comments, sees a cover, or enters a live room (Q8, Q9, Q11). Requiring a segment during viewing drops a large number of short sessions. Restricting to the minute before entry finds recent segments for 71.90% of viewing sessions. The two rules suit different questions.

Short-video vectors and live segment vectors are both 128-dimensional, but are normalized differently. Features can be built within each domain first, then cross-domain mappings validated through shared authors or historical behavior. A model using only authors and categories should serve as the comparison baseline.

## 5 Experimental design

### 5.1 Three benchmarks from the dataset paper

The following follows the [project benchmark description](https://imgkkk574.github.io/KuaiLive-M3/) and [Section 5 of the paper](https://arxiv.org/html/2607.24862v1). The three tasks differ in prediction target and in the unit used to split samples.

#### Q1 Can short-video preferences recommend live-stream authors

Treat short videos as the source domain and live streaming as the target domain. Split the target domain by time into 80% training, 10% validation, and 10% test. Compare single-domain methods such as BPR, SASRec, and LightGCN with cross-domain methods such as CMF and EMCDR, reporting Recall and NDCG at ranks 10, 20, and 40. If simulating real-time recommendation, restrict the source domain to history before the prediction time as well.

#### Q2 How to identify highlight segments in a live stream

Construct segment labels from retention and interactions (likes, comments). Sort by stream start time and assign entire streams to training, validation, and test at 70%, 10%, and 20%. Predict using content vectors, behavior statistics known at that moment, and their combination. Online evaluation sees only current and prior segments; offline ranking may look back over the whole stream.

Candidate models include MLP, GRU, and temporal Transformers. Use mAP and F1@50% for highlight identification, and Kendall τ and Spearman ρ to measure agreement between predicted and label rankings.

#### Q3 Can questionnaires help recommend satisfactory streamers

Build a ranking baseline from play records, then rerank with questionnaire signals. Treat "Notify me when the stream starts" and "Recommend moderately" as positive feedback and "Do not recommend again" as negative feedback. Keep "Tip" separate and do not infer recommendation preference from it.

The paper applies 5-core filtering at the streamer level and leaves one out by time. Each time, one held-out positive streamer is ranked against 99 streamers the user has not interacted with, reporting MRR, HR@1/5/10, and NDCG@5/10. The raw questionnaires lack response times, so reproduction must check the benchmark code's time-alignment rule. Response order alone cannot separate before from after answering.

### 5.2 An additional testable question

If the only concern is how many people will interact in the next minute, Q2 can be reframed as short-term prediction. Evaluate this experiment separately from the highlight ranking above.

Fix prediction time points within each stream and use the most recent segment from the preceding 60 seconds as the content feature. The label is the count of distinct users who liked or commented in the following 60 seconds. Retain a missing flag when no historical segment exists, and handle time points with incomplete future windows separately.

Compare three models on the same sample. The first uses only historical activity; the second adds segment availability and the time gap to the prediction moment; the third adds the normalized segment vector. The difference between the latter two is closer to the incremental predictive value of content itself.

Assign each entire stream to only one dataset. Then vary the lookback window to 30 seconds and 5 minutes and compare results on the full sample versus the matchable subset. Estimate confidence intervals by resampling streams.

### 5.3 Comparison methods across experiments

**Table 22 Methods, data splits, and evaluation metrics**

| ID | Suggested method | Data split | Metrics | Notes |
| --- | --- | --- | --- | --- |
| Q1 | Compare single-domain and cross-domain recommendation | Time-based 80/10/10 | Recall, NDCG@20 | Use only behavior before prediction |
| Q2 | Compare historical activity with classification models adding segments | Stream start time 70/10/20 | PR-AUC, mAP | Segments of one stream never cross partitions |
| Q3 | Questionnaire reranking versus viewing baseline | Leave-one-streamer-out or leave-users-out | MRR, HR, NDCG | Avoid using the response to be predicted |
| Q4 | Stratify by duration, control exposure and author fixed effects | Leave-authors-out, then temporal validation with dates added | Completion rate, share rate, CIs | Check count conflicts |
| Q5 | Predict later viewing from early share counts | Leave-streams-out | Mean absolute error | Avoid future shares |
| Q6 | Group statistics and reweighting | Stratify by historical activity | Coverage, Jaccard | Do not extrapolate to the whole platform |
| Q7 | Identity-behavior cross-tabulation and chi-square test | Full check | Agreement rate, unmatched rate | No record does not prove non-publication |
| Q8 | Early comment features and retention model | Leave-streams-out | Retention rate, out-of-time error | Use only comments before prediction |
| Q9 | Compare later viewing windows by user and stream | Date-based split | Overlap rate, coverage | Temporal order does not prove attribution |
| Q10 | Source fixed effects, DCN with channel features | Stratified validation by source | Group AUC, ECE, NDCG | Use uniform entry weights |
| Q11 | Two-tower model and cross-domain mapping, with/without play sequences | Live time-based 80/10/10 | Recall, NDCG@20, GAUC | Use only plays completed before prediction |
| Q12 | Control host, followers, and start time | Split by start time | Retention rate, duration elasticity, CIs | Use end time only for post-hoc checks |
| Q13 | Cosine similarity graph, GNN, and category baseline | Hold out new videos 8/1/1 | Recall@20, group NDCG | Fall back to category when vectors are missing |
| Q14 | Model by entry, controlling existing follows | Stratified validation by entry | GAUC, ECE, NDCG | Entry correlates with prior intent |

#### Two questions requiring additional data

Q5 can use successful share counts to predict later viewing volume. Public tables contain neither recipients nor forwarding chains, so propagation depth cannot be computed yet. Building a sharing graph and comparing GNNs with author-influence regression becomes appropriate only if propagation links are added.

Q9 can treat non-entry impressions as negative examples for that impression, sample them separately from entries, and compare the discriminative power of GBDT or DeepFM. Split by date 80/10/10 and report AUC, log loss, NDCG@20, and calibration error ECE. Without the full candidate set and impression probabilities, offline scores cannot be treated as click probabilities, nor can inverse propensity weighting directly correct impression bias.

## 6 Order of experiments

Keep one copy of the raw statistics, then try two cleaning variants separately. One drops rows where completions exceed impressions; the other caps completions at impressions. Compare all three results to see whether conclusions are sensitive to cleaning. For comments, shares, and likes, compare before and after deduplication. Exclude rows missing duration only from duration analyses.

**Table 23 Experiment order and preparatory work**

| Batch | Task | Issues to resolve first |
| --- | --- | --- |
| Batch 1 | Cross-domain recommendation, recent plays, cold start (Q1, Q11, Q13) | Reconstruct user history by time. Compare author/category-only baselines with vector-augmented results; report new videos and missing-vector samples separately. |
| Batch 1 | Questionnaires, sampling, impressions (Q3, Q6, Q9) | Check questionnaire-to-viewing correspondence and report coverage by user activity. Keep repeated impressions of the same stream by the same user. |
| Batch 2 | Segments, comments, shares, retention (Q2, Q5, Q8, Q12) | Segment vectors are available, so time alignment and interaction prediction can start first. Confirm the share time zone. |
| Batch 2 | Video content, authors, traffic sources (Q4, Q7, Q10, Q14) | Stratify by author, duration, and entry; compare under identical traffic composition. |
| After extra data | Human highlight evaluation and share propagation paths | Requires independent annotations and forwarding links. Current data can measure interaction peaks and viewing changes after shares. |

## 7 Observation window and time boundaries

The table below lists event endpoints in Beijing time. Time columns are converted from UTC, and comments from Unix milliseconds. The share time zone has not been verified, so raw clock values are kept.

**Table 24 Start and end times of live and short-video events (Beijing time)**

| Event | Earliest record | Latest record |
| --- | --- | --- |
| Cover impression | 2026-03-04 00:00:00.071 | 2026-03-31 23:59:59.721 |
| Live entry | 2026-03-04 00:00:00.000 | 2026-03-31 23:59:59.984 |
| Live like | 2026-03-03 23:59:56.818 | 2026-03-31 23:59:59.038 |
| Live comment | 2026-03-03 23:59:59.669 | 2026-03-31 23:59:59.148 |
| Short-video entry | 1970-01-01 08:01:03.620 | 2026-04-01 13:19:54.400 |

Viewing covers 28 days. The earliest like and comment records fall slightly before midnight of the first day. One short-video entry timestamp falls in 1970; after excluding it, the earliest is still 2019-01-01. When studying contemporaneous behavior, restrict dates explicitly rather than treating the whole table as one time window.

A four-week active-user sample cannot estimate seasonal variation, long-term retention, or platform-wide averages. Questionnaires are also subject to response selection. Viewers' existing interests shape both where they enter and how long they stay and interact. Determining whether changing an entry route lengthens viewing requires an experiment that controls these differences.

### Appendix A Users, creators, and live streams

**Table 25 `author_profile.csv` (shared, 6 fields, 2,184,047 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `author_id` | int | int64 | PK | 11 | Anonymized author ID | |
| `is_photo_author` | int | int64 | ATTR | 1 | Publishes short videos (1 yes / 0 no) | |
| `is_live_author` | int | int64 | ATTR | 1 | Runs live streams (1 yes / 0 no) | |
| `gender` | str | str | ATTR | M | Gender flag, including UNKNOWN | 0.1129% null |
| `age_segment` | str | str | ATTR | 50+ | Age band: 0-12 to 50+ or unknown | 0.1129% null |
| `fans_user_num` | str | str | ATTR | 500w-1000w | Follower bucket: 0-1k to 1000w+ | |

**Table 26 `user_id_set.csv` (shared, 1 field, 21,938 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | ---: | ---: | --- | ---: | --- | --- |
| `user_id` | int | int64 | PK | 10529 | Anonymized user ID (full set shared by both domains) | |

**Table 27 `live_room_set.csv` (live, 1 field, 6,564,013 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | ---: | ---: | --- | ---: | --- | --- |
| `live_id` | int | int64 | PK | 4272965 | Full set of live room IDs (about 6.56 million) | |

**Table 28 `live_room_meta.parquet` (live, 6 fields, 6,564,013 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `author_id` | int | int64 | FK | 2084970 | Anonymized host ID | |
| `live_id` | int | int64 | PK | 8574 | Anonymized live room ID | |
| `live_name` | str | str | ATTR | Nice to meet you | Live room title (empty when unavailable; example translated) | 11.48% null |
| `start_timestamp` | timestamp | datetime64[us] | TIME | 2026-03-03 13:00:00.697000 | Stream start time (millisecond precision) | |
| `end_timestamp` | timestamp | datetime64[us] | TIME | 2026-03-05 07:46:34.224000 | Stream end time, null if still live at collection | 0.4096% null |
| `live_duration` | int | float64 | ATTR | 153993527.0 | Duration from start to end (milliseconds) | 0.4096% null |

**Table 29 `live_emb_64.parquet` (live, 2 fields, 6,502,107 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `live_id` | int | int64 | FK | 31 | Live room ID | |
| `embedding` | array[float] | object | EMB | [-0.314, 0.126, -0.088, ...] | 64-dimensional room-level aggregate content vector | |

Declared types come from the project documentation; storage types reflect local reads. Roles are marked by purpose: PK (primary key), FK (foreign key), TIME, ATTR (attribute), and EMB (embedding). Examples are non-null values from the first 20,000 rows, with vectors showing only the first few dimensions.

### Appendix A Live viewing and impressions

**Table 30 `live_interaction.csv` (live, 20 fields, 35,806,596 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `user_id` | int | int64 | FK | 15624 | Anonymized user ID | |
| `author_id` | int | int64 | FK | 2042260 | Anonymized host ID | |
| `live_id` | int | int64 | FK | 5324237 | Anonymized live room ID | |
| `live_play_start_timestamp` | timestamp | str | TIME | 2026-03-26 06:38:20.956 | Viewing start (millisecond precision, UTC) | |
| `live_play_end_timestamp` | timestamp | str | TIME | 2026-03-26 06:38:24.764 | Viewing end (millisecond precision, UTC) | |
| `p_date` | str | int64 | TIME | 20260326 | Date partition yyyyMMdd (Beijing time) | |
| `live_source_category` | str | str | ATTR | live_more_square | Source page for room entry (21 observed values) | |
| `enter_live_action` | str | str | ATTR | SLIDE_UP_ENTER | Entry action (8 observed values) | |
| `is_auto_play` | int | int64 | ATTR | 0 | Whether entry was via auto-play | |
| `is_follow_enter` | int | int64 | ATTR | 0 | Whether the host was followed at entry | |
| `is_follow_leave` | int | int64 | ATTR | 0 | Whether the host was followed at exit | |
| `play_duration` | int | int64 | ATTR | 3808 | Viewing duration (milliseconds) | |
| `like_cnt` | int | int64 | ATTR | 0 | Likes within the session | Differs from detail counts |
| `comment_cnt` | int | int64 | ATTR | 0 | Comments within the session (including voice comments) | |
| `send_gift_cnt` | int | int64 | ATTR | 0 | Number of gift-sending actions | |
| `send_gift_num` | int | int64 | ATTR | 0 | Number of virtual gift items sent | |
| `follow_author_cnt` | int | int64 | ATTR | 0 | Follows within the session | |
| `cancel_follow_author_cnt` | int | int64 | ATTR | 0 | Unfollows within the session | |
| `share_cnt` | int | int64 | ATTR | 0 | Shares within the session | |
| `report_live_cnt` | int | int64 | ATTR | 0 | Reports within the session | |

**Table 31 `live_show.parquet` (live, 4 fields, 92,530,214 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `live_id` | int | int64 | FK | 4273661 | Anonymized live room ID | |
| `user_id` | int | int64 | FK | 9755 | Anonymized user ID | |
| `author_id` | int | int64 | FK | 2171342 | Anonymized host ID | |
| `show_timestamp` | timestamp | datetime64[us] | TIME | 2026-03-21 14:48:57.100000 | Cover impression without entering (UTC) | |

This impression is recorded only when a cover is seen in the feed without entering the live room. To study user-stream overlap, deduplicate first; to count impression frequency, keep every impression.

### Appendix A Live interaction and questionnaires

**Table 32 `live_comment.csv` (live, 5 fields, 8,281,923 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| `live_stream_id` | int | int64 | FK | 5278928 | Anonymized live room ID (synonymous with `live_id`) | Same as `live_id` |
| `user_id` | int | int64 | FK | 5079 | Commenting user ID | |
| `author_id` | int | int64 | FK | 1250706 | Host ID | |
| `content` | str | str | ATTR | [emoji comment] | Comment body (example translated) | |
| `comment_ts` | int | int64 | TIME | 1774497611230 | Unix millisecond timestamp (UTC) | |

**Table 33 `live_like.csv` (live, 3 fields, 49,540,590 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `user_id` | int | int64 | FK | 17698 | Liking user ID | |
| `live_id` | int | int64 | FK | 3485336 | Liked live room ID | |
| `like_timestamp` | timestamp | str | TIME | 2026-03-18 11:31:08.615 | Like time (string with milliseconds, UTC) | |

**Table 34 `live_share.csv` (live, 5 fields, 221,334 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `user_id` | int | int64 | FK | 20681 | Sharing user ID | |
| `live_id` | int | int64 | FK | 3971 | Shared live room ID | |
| `author_id` | int | int64 | FK | 713860 | Host ID | |
| `share_timestamp` | timestamp | str | TIME | 2026-03-04 00:45:24.745 | Share time (string with milliseconds) | |
| `is_share_success` | int | int64 | ATTR | 1 | Whether the share succeeded (1 yes / 0 no) | |

**Table 35 `live_questionnaire.csv` (live, 5 fields, 25,403 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `author_id` | int | int64 | FK | 12884 | Host ID | |
| `live_stream_id` | int | int64 | FK | 4131108 | Live room ID at the time of response | Same as `live_id` |
| `user_id` | int | int64 | FK | 150 | Responding user ID | |
| `select_option` | str | str | ATTR | ["Notify at start"] | First-choice answer (list string; example translated) | |
| `second_select_option` | str | str | ATTR | empty | Follow-up answer (free text, sentinel "empty") | |

`live_stream_id` in comments and questionnaires points to the same live stream as `live_id` in viewing. Questionnaire options are grouped by the first list element; "empty" in the follow-up column means no usable follow-up content.

### Appendix A Aggregated short-video behavior and metadata

**Table 36 `photo_interaction.csv` (short video, 14 fields, 55,870,760 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `user_id` | int | int64 | FK | 18449 | Anonymized user ID | |
| `photo_id` | int | int64 | FK | 2 | Short-video ID | |
| `author_id` | int | int64 | FK | 8 | Author ID | |
| `show_cnt` | int | int64 | ATTR | 1 | Impression count | |
| `complete_play_cnt` | int | int64 | ATTR | 1 | Completion count | |
| `play_progress` | float | float64 | ATTR | 1.0 | Mean play progress in [0,1] | |
| `like_cnt` | int | int64 | ATTR | 0 | Like count | |
| `cancel_like_cnt` | int | int64 | ATTR | 0 | Unlike count | |
| `direct_comment_cnt` | int | int64 | ATTR | 0 | Direct comments | |
| `reply_comment_cnt` | int | int64 | ATTR | 0 | Reply comments | |
| `comment_stay_duration` | int | int64 | ATTR | 6435 | Dwell time in the comment area (milliseconds) | |
| `follow_cnt` | int | int64 | ATTR | 0 | Follows attributed to the video | |
| `cancel_follow_cnt` | int | int64 | ATTR | 0 | Unfollows attributed to the video | |
| `share_cnt` | int | int64 | ATTR | 0 | Successful shares | |

**Table 37 `photo_id_set.csv` (short video, 1 field, 6,741,159 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | ---: | ---: | --- | ---: | --- | --- |
| `photo_id` | int | int64 | PK | 144 | Full set of short-video IDs (about 6.74 million) | |

**Table 38 `photo_meta.parquet` (short video, 6 fields, 6,740,415 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `photo_id` | int | int64 | FK | 41903 | Short-video ID | |
| `author_id` | int | int64 | FK | 778967 | Author ID | |
| `duration` | int | float64 | ATTR | 12996.0 | Video duration (milliseconds) | |
| `display_type` | int | int64 | ATTR | 2 | Display format code (meaning unpublished) | |
| `cover_title` | str | str | ATTR | "In front of my son I feel small and old" | Cover title text (example translated) | |
| `video_texts` | str | str | ATTR | [{"text":"Call Jiajia","frame":"0-393"}] | In-video text from OCR and captions (example translated) | |

**Table 39 `photo_tag.csv` (short video, 5 fields, 6,175,147 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `photo_id` | int | int64 | FK | 913777 | Short-video ID | |
| `first_level_category_name` | str | str | ATTR | Curiosities | Level-1 category name (example translated) | |
| `second_level_category_name` | str | str | ATTR | Niche novelty culture | Level-2 category name (example translated) | |
| `third_level_category_name` | str | str | ATTR | ASMR | Level-3 category name | |
| `fourth_level_category_name` | str | str | ATTR | UNKNOWN | Level-4 category name | |

The aggregate table counts valid plays by day but provides no date column. Use the individual play table to reconstruct order. Level-1 categories include "Other"; UNKNOWN at lower levels means the label at that level is missing.

### Appendix A Short-video plays and two 128-dimensional vector sets

**Table 40 `photo_play.parquet` (short video, 10 fields, 111,329,814 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `user_id` | int | int64 | FK | 1 | Anonymized user ID | |
| `photo_id` | int | int64 | FK | 2728760 | Short-video ID | |
| `author_id` | double | float64 | FK | 563768.0 | Author ID (133 rows missing) | 0.0001195% null |
| `enter_timestamp` | timestamp | datetime64[us] | TIME | 2026-03-05 14:22:20.159000 | Time of entering the play page (millisecond precision) | 0.07914% null |
| `leave_timestamp` | timestamp | datetime64[us] | TIME | 2026-03-05 14:22:42.281000 | Time of leaving the play page (millisecond precision) | 0.1037% null |
| `enter_play_type` | str | str | ATTR | CLICK_ENTER | Play entry route such as click, swipe, or auto-play | |
| `is_complete_play` | int | int64 | ATTR | 0 | Whether the play completed | |
| `like_status_type` | int | int64 | ATTR | 1 | Like status transition code, see Section 3.2.4 | |
| `is_follow_before_play` | int | int64 | ATTR | 1 | Whether the author was followed before the play | |
| `is_follow_after_play` | int | int64 | ATTR | 1 | Whether the author was followed after the play | |

**Table 41 `photo_emb_128.parquet` (short video, 2 fields, 5,498,631 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `photo_id` | int | int64 | PK | 602722 | Short-video ID | |
| `feature` | array[float] | object | EMB | [-0.043, 0.042, -0.043, ...] | 128-dimensional multimodal content vector (L2 normalized) | |

**Table 42 `live_emb_128_ts/` (live, 4 fields, 88,223,794 rows)**

| Field | Declared type | Storage type | Role | Real example | Meaning | Notes |
| --- | --- | --- | --- | ---: | --- | --- |
| `live_stream_id` | str | str | FK | 7082 | Stream ID, matches `live_id` after integer conversion | Same as `live_id`, cast to integer |
| `segment_id` | str | str | PK | 5571 | Segment ID unique across shards | Unique across shards |
| `feature_128` | array[float] | object | EMB | [9.558, -17.657, 11.223, ...] | 128-dimensional segment vector, not unit-normalized | |
| `timestamp` | int64 | int64 | TIME | 1772553831461 | Segment end time, Unix milliseconds | Segments vary in length |

Shards part00 through part17 in the segment directory share the same schema. Segments of one stream can span multiple files; after merging, sort by time and numeric segment ID. Whether the two 128-dimensional vector sets share an aligned feature space still needs verification.

### Appendix B Cross-table field mapping

**Table 43 Identifier and count fields shared across tables**

| Field | Tables | Logical tables involved | Role |
| --- | ---: | --- | --- |
| `author_id` | 10 | author_profile, live_interaction, live_show, live_comment, live_share, live_questionnaire, photo_interaction, photo_meta, live_room_meta, photo_play | Shared join key |
| `user_id` | 9 | user_id_set, live_interaction, live_show, live_comment, live_like, live_share, live_questionnaire, photo_interaction, photo_play | Shared join key |
| `live_id` | 7 | live_interaction, live_show, live_like, live_share, live_room_set, live_emb_64, live_room_meta | Shared join key |
| `photo_id` | 6 | photo_interaction, photo_id_set, photo_meta, photo_tag, photo_play, photo_emb_128 | Shared join key |
| `live_stream_id` | 3 | live_comment, live_questionnaire, live_emb_128_ts | Shared join key |
| `like_cnt` | 2 | live_interaction, photo_interaction | Same-named attribute/ID |
| `share_cnt` | 2 | live_interaction, photo_interaction | Same-named attribute/ID |

#### Joining records at different granularities

1. **Users and authors.** Use `user_id` to aggregate a user's activity across both domains, and `author_id` to link creator profiles. The two anonymized identifier types have different meanings and are not interchangeable.
2. **Streams and segments.** `live_stream_id` in the segment table is a string; converting all values to integers is lossless. Align streams first, then look up the nearest prior segment.
3. **Videos and plays.** Join plays, duration, categories, and vectors by `photo_id`. Aggregate before joining to avoid double counting.
4. **Same-named counts.** Both domains have `like_cnt` and `share_cnt`. Short-video follows use `follow_cnt` and live follows use `follow_author_cnt`. Prefix count columns with the business line when merging tables and keep their respective units.
5. **Time bases.** Impressions, viewing, and likes are converted from UTC. Check partition dates in Beijing time. The share time zone remains to be confirmed.

### Appendix C Primary and foreign key checks

Deduplicate non-null identifiers in each source table. By default, the target column shares the source name, with `live_stream_id` mapped to `live_id`. 1:1 means at most one source row per identifier; N:1 means multiple source rows can map to the same identifier.

![Hit rates of unique identifiers across tables (blank means no corresponding field)](assets/kuailive-m3-data-analysis-report/fig25_relation_map-en.png)

**Figure 35 Hit rates of unique identifiers across tables (blank means no corresponding field)**

**Table 44 Overlap of user–stream pairs across tables**

| Pair check | Source pairs | Overlapping pairs | Overlap rate |
| --- | ---: | ---: | ---: |
| Impressions and viewing | 41,691,227 | 17,579,293 | 42.17% |
| Sessions with likes and like details | 734,789 | 734,185 | 99.92% |

### Appendix C Single-field match details

**Table 45 Matching of non-null unique identifiers to their target full sets**

| Source table | Source field | Target table | Relation | Distinct keys | Hits | Hit rate |
| --- | --- | --- | --- | ---: | ---: | ---: |
| live_comment | `user_id` | user_id_set | N:1 | 20,521 | 20,521 | 100.0000% |
| live_comment | `author_id` | author_profile | N:1 | 181,263 | 181,263 | 100.0000% |
| live_comment | `live_stream_id` | live_room_set | N:1 | 668,995 | 668,995 | 100.0000% |
| live_questionnaire | `user_id` | user_id_set | N:1 | 21,729 | 21,729 | 100.0000% |
| live_questionnaire | `author_id` | author_profile | N:1 | 18,562 | 18,562 | 100.0000% |
| live_questionnaire | `live_stream_id` | live_room_set | N:1 | 23,898 | 23,898 | 100.0000% |
| live_show | `user_id` | user_id_set | N:1 | 21,938 | 21,938 | 100.0000% |
| live_show | `author_id` | author_profile | N:1 | 1,048,132 | 1,048,132 | 100.0000% |
| live_show | `live_id` | live_room_set | N:1 | 6,492,093 | 6,492,093 | 100.0000% |
| live_like | `user_id` | user_id_set | N:1 | 20,483 | 20,483 | 100.0000% |
| live_like | `live_id` | live_room_set | N:1 | 568,262 | 568,262 | 100.0000% |
| live_interaction | `user_id` | user_id_set | N:1 | 21,938 | 21,938 | 100.0000% |
| live_interaction | `author_id` | author_profile | N:1 | 1,061,343 | 1,061,343 | 100.0000% |
| live_interaction | `live_id` | live_room_set | N:1 | 6,564,013 | 6,564,013 | 100.0000% |
| live_share | `user_id` | user_id_set | N:1 | 11,424 | 11,424 | 100.0000% |
| live_share | `author_id` | author_profile | N:1 | 30,296 | 30,296 | 100.0000% |
| live_share | `live_id` | live_room_set | N:1 | 77,272 | 77,272 | 100.0000% |
| live_emb_64 | `live_id` | live_room_set | 1:1 | 6,502,107 | 6,502,107 | 100.0000% |
| photo_interaction | `user_id` | user_id_set | N:1 | 21,912 | 21,912 | 100.0000% |
| photo_interaction | `author_id` | author_profile | N:1 | 1,310,087 | 1,309,349 | 99.9437% |
| photo_interaction | `photo_id` | photo_id_set | N:1 | 6,741,159 | 6,741,159 | 100.0000% |
| photo_meta | `author_id` | author_profile | N:1 | 1,311,011 | 1,309,280 | 99.8680% |
| photo_meta | `photo_id` | photo_id_set | 1:1 | 6,740,415 | 6,740,415 | 100.0000% |
| photo_tag | `photo_id` | photo_id_set | 1:1 | 6,175,147 | 6,175,147 | 100.0000% |
| live_room_meta | `author_id` | author_profile | N:1 | 1,061,343 | 1,061,343 | 100.0000% |
| live_room_meta | `live_id` | live_room_set | 1:1 | 6,564,013 | 6,564,013 | 100.0000% |
| photo_play | `user_id` | user_id_set | N:1 | 21,936 | 21,936 | 100.0000% |
| photo_play | `author_id` | author_profile | N:1 | 1,310,540 | 1,309,389 | 99.9122% |
| photo_play | `photo_id` | photo_id_set | N:1 | 6,741,159 | 6,741,159 | 100.0000% |
| photo_emb_128 | `photo_id` | photo_id_set | 1:1 | 5,498,631 | 5,498,631 | 100.0000% |
| live_emb_128_ts | `live_stream_id` | live_room_set | N:1 | 6,502,107 | 6,502,107 | 100.0000% |

After deduplicating by author, the aggregate short-video table reaches a 99.9437% profile match rate. By row count, 349,133 rows are unmatched, giving a 99.3751% match rate.
