---
source_id: ota_et_al_2025
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Pathways to Conspiracy Theorizing on YouTube in Japan"
authors:
  - "Ota, Koki"
  - "Chujyo, Masaki"
  - "Toriumi, Fujio"
year: 2025
venue: "Proceedings of the Nineteenth International AAAI Conference on Web and Social Media (ICWSM 2025), Poster Papers"
doi: "10.1609/icwsm.v19i1.35965"
temporal_scope: "Vaccine-keyword channel discovery and focal data from April 2021-September 2024; creator histories analyzed from channel inception through September 30, 2024"
themes:
  - cross-linguistic-variation
  - recommendation-radicalization
  - creator-economy
project_modules:
  - taxonomy
  - classification-llm
  - public-affairs
census_papers:
  - paper1-attention-economy
  - study3-media-system
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 38
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Ota, Chujyo, and Toriumi (2025) — Pathways to Conspiracy Theorizing on YouTube in Japan

## Full Citation

Ota, Koki, Masaki Chujyo, and Fujio Toriumi. 2025. "Pathways to Conspiracy Theorizing on YouTube in Japan." *Proceedings of the Nineteenth International AAAI Conference on Web and Social Media* 19 (1): 2635–2641. https://doi.org/10.1609/icwsm.v19i1.35965.

## One-Sentence Contribution

This poster paper constructs a thresholded, vaccine-keyword-discovered corpus of 850 Japanese-language YouTube channels, classifies channel and video conspiracism, and uses within-channel trajectories plus an aggregate comment-transition network to propose creator and viewer "pathways" toward vaccine-conspiracy content (pp. 2635–2638). [🤖]

## Research Question

The study asks how vaccine-conspiracy content changes over creators' posting histories and which channel categories occupy aggregate comment-transition paths that can reach dedicated conspiracist channels (pp. 2635, 2637–2638). [🤖]

## Data, Sample, Geography, and Period

- **Discovery frame:** The authors used the YouTube Data API to identify Japanese-language creators whose posted videos contained vaccine-related Japanese keywords commonly associated with conspiratorial discourse. Examples translated in the paper are vaccine, ivermectin, Pfizer, Moderna, shedding, and microchip (p. 2636). [🤖]
- **Query transparency:** The paper gives examples rather than the complete keyword list and does not print the original Japanese query strings, retrieval parameters, result depth, initial hit count, deduplication procedure, or recall audit (p. 2636). [🤖]
- **Channel eligibility:** Retained channels had at least 1,000 subscribers, at least 100 total videos, and at least 10 uploads from April 2021 through September 2024. Predominantly unrelated channels, with gaming given as the example, were removed (p. 2636). [🤖]
- **Final channel denominator:** 850 channels were manually assigned to six mutually exclusive categories (p. 2636). [🤖]
- **Video and comment denominators:** Table 1 reports 32,001 videos and 6,448,577 comments across the 850 channels (p. 2636). [🤖] Because every eligible channel had at least 100 total uploads but the table averages only 37.65 videos per channel, the table cannot represent every lifetime upload. The paper does not state with enough precision whether the table counts keyword-matched videos, period-bounded videos, or another analysis subset. [🤖]
- **Creator-trajectory denominator:** The temporal analysis is limited to the 143 channels labeled Conspiracists or Monetized Conspiracists and analyzes their videos from channel inception through September 30, 2024 (p. 2637; Figure 1). [🤖]
- **Viewer-network denominator:** The largest weakly connected component of the filtered comment-transition network has 300 channel nodes and 2,518 edges, with average degree 16.8 (p. 2638). The paper does not report the number of unique commenters or raw user transitions underlying that component. [🤖]
- **Geography and language:** The observed frame is Japanese-language vaccine-related creators, not a probability sample of channels in Japan, Japanese audiences, or all Japanese-language YouTube (pp. 2636, 2639). [🤖]

## Channel Annotation

A single annotator assigned each channel to one of six categories after reviewing sampled video titles and thumbnails, video content when needed, video and channel descriptions, and channel banners (p. 2636). [🤖]

1. **Conspiracists:** channels dedicated to vaccine conspiracy theories, presented without an apparent intent to monetize (p. 2636). [🤖]
2. **Monetized Conspiracists:** entertainment-oriented or sensational vaccine-conspiracy channels described as typically monetized and as using suggestive rather than explicit endorsement (p. 2636). [🤖]
3. **Spiritual Creators:** channels integrating vaccines into fortune-telling, astrology, or other spiritual or metaphysical content (p. 2636). [🤖]
4. **Political Creators:** channels discussing vaccines through policy and government-response frames (p. 2636). [🤖]
5. **Mass Media:** traditional-media channels posting television news or similar material (p. 2636). [🤖]
6. **Others:** channels with occasional vaccine-related posts whose main focus is an adjacent area such as health care, veterinary medicine, or finance and which the annotator judged not to engage in conspiracy theories (p. 2636). [🤖]

The categories mix topic, organizational form, presentation style, inferred intent, and monetization. The paper does not operationalize how actual monetization was verified or how "apparent intention" and strategic avoidance were distinguished. Because a single annotator coded the channels and no channel-level reliability or validation sample is reported, these labels should be treated as exploratory rather than as a validated general taxonomy (p. 2636). [🤖]

## Video Classification and Creator-Trajectory Methods

For the 143 Conspiracist and Monetized Conspiracist channels, the authors divide each channel's ordered video history into five equal segments and calculate a conspiracy-video rate in each segment (p. 2637). [🤖]

GPT-4o-mini scores each video's title and description on a five-point conspiracism scale. Scores 4–5 are binarized as conspiratorial and 1–3 as nonconspiratorial (p. 2637). On a manually annotated sample of 100 videos, the binary classifier achieves precision 0.90, recall 0.98, and F1 0.94; the paper does not report prevalence, a confusion matrix, annotator independence, or uncertainty around those estimates (p. 2637). [🤖]

K-means with dynamic time warping groups the five-point channel trajectories into four clusters, with `k=4` selected by an elbow criterion (p. 2637). Figure 1 reports cluster sizes of 58, 39, 28, and 18 channels (p. 2637). [🤖]

To summarize engagement change, the paper compares median views, likes, and comments in each channel's first and last 40% of videos. A metric is coded as increased if the late median is more than twice the early median, decreased if it is less than half, and otherwise stable (p. 2637). [🤖]

## Comment-Transition and Random-Walk Methods

The viewer analysis treats sequences of comments by the same user across channels as a proxy for viewing history. An edge requires at least five cross-channel comment transitions, and paired comments must occur within one day. Only the largest weakly connected component is analyzed (p. 2638). [🤖]

The authors simulate 100 weighted random walks from each of the 300 nodes, stopping after at most 10 steps or when no transition remains, and calculate the probability that a walk reaches a Conspiracist channel at least once (p. 2638). [🤖]

This analysis measures simulated reachability in an aggregate, thresholded network of public commenters. It does not observe watch histories, recommendation impressions, clicks, belief change, or whether a particular user actually traversed the simulated multi-step path. It therefore cannot establish an algorithmic rabbit hole or individual progression toward more extreme beliefs. [🤖]

## Main Findings

1. The 850-channel inventory contains 40 Conspiracists, 103 Monetized Conspiracists, 28 Political Creators, 114 Spiritual Creators, 71 Mass Media channels, and 494 Others (p. 2636). [🤖]
2. Table 1 reports 2,003 videos and 292,639 comments for Conspiracists and 4,164 videos and 416,537 comments for Monetized Conspiracists. On a per-channel basis, Conspiracists average more videos (50.08 versus 40.43) and comments (7,315.98 versus 4,044.05), contrary to a simple claim that the monetized category is uniformly more vigorous (p. 2636). [🤖]
3. Cluster 2, containing 28 of the 143 focal channels, rises from roughly 20% conspiratorial videos in the first segment to more than 80% in the final segment. Cluster 3 contains 18 channels and rises more modestly from roughly 20% to 40% (pp. 2637–2638). [🤖]
4. In Cluster 2, about 60% of channels are classified as increasing for each of views, likes, and comments under the twofold-median rule. The average change in views differs between rising Clusters 2 and 3 (`t=2.23`, `p=0.032`) (pp. 2637–2638). [🤖]
5. The random-walk curves show greater simulated reachability of Conspiracist nodes when starting from Monetized Conspiracist and Spiritual Creator nodes than from Mass Media or Others nodes; by step 10, the plotted probabilities are approximately 38%, 29%, 25%, and 20%, respectively (p. 2638). [🤖] The paper reports no uncertainty intervals or pairwise significance tests for these curves and notes that Spiritual Creator channels have limited representation in the network (p. 2638). [🤖]

## What the Evidence Does and Does Not Establish

The evidence supports three bounded descriptive claims: a selected Japanese vaccine-discourse channel universe contains multiple creator types; a subset of already conspiracy-labeled channels increased its share of conspiratorial titles and descriptions over its posting history; and aggregate comment-transition structure makes some channel categories more proximate to dedicated conspiracist nodes than others (pp. 2636–2638). [🤖]

The paper's stronger incentive language is not identified by the design. Rising conspiracism and engagement are measured over the same channel histories without a counterfactual, revenue data, monetization shocks, or controls for channel age, topic, external events, moderation, or secular audience growth. Engagement could encourage conspiratorial supply, conspiratorial supply could attract engagement, or both could respond to other changes. A between-cluster `t` test does not resolve direction (pp. 2637–2639). [🤖]

Likewise, "gateway" is best read as network reachability, not observed escalation. Commenting is a selected behavior among viewers; same-day comment sequences do not reveal intervening videos or recommender exposure; the random walks can concatenate transitions made by different users; and the largest-component restriction excludes most of the 850 annotated channels (pp. 2638–2639). [🤖]

## Limitations / Scope Conditions

- Keyword discovery centers vaccine discourse and includes only channels above subscriber, lifetime-upload, and period-activity thresholds, so the study omits small, new, inactive, non-keyword-using, deleted, and successfully moderated channels (pp. 2636, 2639). [🤖]
- The authors explicitly note that more extreme videos or channels may already have been removed, limiting observed severity (p. 2639). [🤖]
- The channel taxonomy is single-coded and partly inferred from style and apparent motive; channel-level reliability is not reported (p. 2636). [🤖]
- The 100-video classifier validation is encouraging but small and incompletely documented, and title-description classification can miss claims expressed only in audio, visuals, irony, or Japanese pragmatic context (p. 2637). [🤖]
- Cluster results have no holdout replication, sensitivity analysis for `k`, uncertainty bands, multiple-testing discussion, or controls for historical periods shared across channels (pp. 2637–2638). [🤖]
- Comment transitions are an author-acknowledged proxy that may not capture actual viewing behavior (p. 2639). [🤖]
- The Japanese-language, vaccine-centered frame limits cultural, topical, and platform-wide generalization (p. 2639). [🤖]
- The paper states that the dataset is not publicly released (p. 2640). [🤖]

## Temporal Scope

The focal period runs from April 2021 through September 2024, spanning pandemic vaccination, later policy normalization, and the mature Shorts era. The study does not separate Shorts from long-form videos or model contemporaneous policy and moderation changes (pp. 2635–2639). [🤖]

## Key Quotes

No direct quotation is needed; the paper's operational definitions, estimates, and interpretation boundaries are paraphrased above with printed-page citations. [🤖]

## Relation to This Project

- **Methods companion:** Useful example of how a language-specific topical corpus compounds keyword, threshold, moderation, annotation, and commenter-selection filters. It should not be treated as having a known platform denominator. [PROJECT] [🤖]
- **Paper 1 (attention economy):** Provides a testable association between increasing conspiratorial supply and engagement in a small focal subset, but it does not establish that monetization causes the content shift or that engagement is revenue. [PROJECT] [🤖]
- **Paper 2 (mobility):** The ordered-history clustering suggests a possible creator-content transition design, but mobility between channel categories is not observed and the sample is conditioned on final conspiracy labels. [PROJECT] [🤖]
- **Study 3 (media system):** The six-way categorization distinguishes mass media, political, spiritual, entertainment-styled conspiracist, and other channels, while also demonstrating why organization, topic, motive, and format should be coded as separate variables. [PROJECT] [🤖]
- **Study 5 (cross-language):** Supplies rare post-2021 Japanese-language evidence but only for vaccine-keyword channels; its results benchmark a topical subcommunity, not Japanese-language view share or overall category prevalence. [PROJECT] [🤖]

## Linked Claims

- `claim_recommendation_japan_comment_network_gateway_proxy`
- `claim_creator_economy_japan_conspiracism_engagement_association`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[recommendation_radicalization]], [[creator_economy]]
- **Methods:** [[channel_classification]]
- **Debates:** [[rabbit_hole_debate]]
- **Related sources:** [[ribeiro_et_al_2020]], [[faddoul_et_al_2020]], [[mcgrady_2025]]
