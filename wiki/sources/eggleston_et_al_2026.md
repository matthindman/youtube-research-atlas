---
source_id: eggleston_et_al_2026
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "TubeCensus: A Transparent, Replicable, and Large-Scale Census of YouTube Channels and their Subscriber Counts Over Time"
authors: [Chloe Eggleston, Abram Handler, Maria Leonor Pacheco]
year: 2026
venue: "Proceedings of the International AAAI Conference on Web and Social Media 20(1)"
doi: "10.1609/icwsm.v20i1.42782"
temporal_scope: "Internet Archive captures from 2006 through 2023; video-volume coverage sampled in October 2025"
themes: [descriptive-deficit, governance-data-access]
project_modules: [denominator, discovery-completeness, activity-tail, mobility, api-compliance]
census_papers: [methods-companion, paper1-attention-economy, paper2-mobility]
census_relevance: high
verification:
  machine_extracted: 25
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Eggleston, Handler, and Pacheco (2026) — TubeCensus

## Full Citation

Eggleston, Chloe, Abram Handler, and Maria Leonor Pacheco. 2026. “TubeCensus: A Transparent, Replicable, and Large-Scale Census of YouTube Channels and their Subscriber Counts Over Time.” *Proceedings of the International AAAI Conference on Web and Social Media* 20(1): 2780–2793. https://doi.org/10.1609/icwsm.v20i1.42782.

## One-Sentence Contribution

TubeCensus turns Internet Archive captures into a reproducible index of at least 106 million YouTube channel IDs and longitudinal subscriber observations, while showing that this exceptionally large archive is still a popularity-skewed, nonprobability frame rather than a complete platform census (pp. 2781, 2783–2785). [🤖]

## Research Question

Can historical YouTube channel pages in the Internet Archive be converted into an open, reproducible, longitudinal dataset of channels and subscriber counts, and how much of YouTube and its prominent creator population does that archive cover (pp. 2780–2781)? [🤖]

## Data, Sample, Geography, and Period

- **Data:** Internet Archive CDX indexes and archived pages for four YouTube channel-URL formats—username, channel ID, custom URL, and handle—plus validation comparisons with Social Blade lists (pp. 2781–2783, 2785–2787). [🤖]
- **Sample:** 1.21 billion archived channel-page snapshots and at least 106 million distinct channel IDs; the distinct-ID count is a conservative lower bound because early username URLs cannot always be matched across URL formats (pp. 2782–2783). [🤖]
- **Geography/language:** The channel archive is not geographically or linguistically restricted, but the paper’s exploratory topic model is limited to 208,893 channels with English descriptions of at least 20 characters (pp. 2786–2787). [🤖]
- **Period:** The released capture index covers 2006 through the end of 2023. A stratified audit used to estimate the archived channels’ video production was run in October 2025 (pp. 2781, 2784–2785). [🤖]

## Methods

The authors enumerate archived URLs in the Internet Archive’s CDX indexes, canonicalize channel identifiers where possible, and release channel identifiers, capture locations/timestamps, and subscriber-count extraction software. They validate prominent-creator coverage against Social Blade lists, audit subscriber-count recovery, and assess archive selection by correlating capture frequency with subscriber counts (pp. 2781–2787). [🤖]

For the platform-volume comparison, they draw a random sample of 34,000 archived channel IDs stratified by number of captures, retrieve each channel’s current video count where possible, estimate a mean of 46.3 videos per channel (SE 2.3), and multiply that mean by the 106 million-ID lower bound. The resulting 95% interval of 4.39–5.34 billion videos is compared with prior estimates of YouTube’s total video stock (pp. 2784–2785). [🤖]

## Main Findings

1. TubeCensus contains at least 106 million channel IDs and historical subscriber observations reaching back to 2006, making it far larger and more longitudinal than the public channel datasets used as comparisons in the paper (pp. 2780–2783). [🤖]
2. Capture depth is popularity-skewed. Among channels with at least 20 captures, Spearman correlations between capture count and subscriber count range from 0.221 for custom URLs to 0.432 for channel-ID URLs, so prominent creators tend to have deeper histories (pp. 2784–2785). [🤖]
3. The authors estimate that the archived channel IDs produced 4.39–5.34 billion videos, approximately 30–36% of prior estimates of all videos on YouTube. This is a **video-stock share estimate**, not an estimate that 30–36% of channels or views are covered (pp. 2784–2785). [🤖]
4. Coverage of prominent creators is high in the tested historical cohorts: the 2006–2013 cohort overlaps 96% of a Social Blade top-500 list, while the 2014–2016 cohort reaches roughly 90% overlap in the aggregate top 5,000 comparison; less-subscribed category lists have thinner capture histories (pp. 2785–2787). [🤖]
5. An exploratory analysis of the 75 largest channels in January 2014 finds many subscriber trajectories that resemble logistic or S-shaped growth, with celebrity and spinoff channels among the departures. The analysis is illustrative and head-selected, not a population estimate of channel mobility (pp. 2787–2788). [🤖]

## Limitations / Scope Conditions

- The Internet Archive does not disclose a fully reconstructable channel-selection mechanism, and capture frequency is positively associated with subscriber counts. The frame therefore cannot supply channel-inclusion probabilities or unbiased all-channel prevalence estimates (pp. 2783–2785). [🤖]
- The 106 million figure is a lower bound on distinct archived channel IDs, not an estimate of YouTube’s full channel denominator. Cross-format deduplication is especially uncertain for early username URLs (pp. 2782–2783). [🤖]
- The 30–36% claim concerns estimated **video counts produced by archived channels**. The paper does not estimate archived channels’ share of platform views, subscribers, or all channels (pp. 2784–2785). [🤖]
- The released dataset does not link channels to videos and contains no video-level content, viewership, comment, or recommendation data (pp. 2783–2784, 2791). [🤖]
- Social Blade validates coverage only for visible creator cohorts; it is not an independent platform-wide ground truth. The English-description topic model is likewise a filtered exploratory subset rather than a topic distribution for YouTube (pp. 2785–2787). [🤖]

## Temporal Scope

The archive spans several YouTube eras, including the pre-2012 username regime, channel-ID and custom-URL periods, and the post-2022 handle regime. Longitudinal subscriber histories inherit uneven archival depth across those eras, and the video-count audit observes channels as of October 2025 rather than reconstructing historical upload stocks at each capture date (pp. 2781–2785). [🤖]

## Key Quotes

> “our resulting dataset contains over 106M unique channels” (p. 2781). [🤖]

> “our data is inherently biased towards popular and prominent creators” (p. 2784). [🤖]

## Relation to This Project

- **Methods companion:** [PROJECT] Provides a large, open archival comparator for channel discovery, identifier normalization, longitudinal subscriber extraction, and coverage validation. It also supplies a concrete warning that archive size and head coverage do not establish probability-sample completeness. [🤖]
- **Paper 1 (attention economy):** [PROJECT] Supplies a high-coverage channel frame and historical subscriber signal, but its 30–36% result cannot be used as a view-share denominator or as evidence that the archive contains the same share of attention. [🤖]
- **Paper 2 (mobility):** [PROJECT] Offers longitudinal subscriber histories and an exploratory S-curve result, while the popularity-dependent capture process must be modeled or bounded before estimating mobility for the broader creator population. [🤖]
- **Later studies:** [PROJECT] The channel index can help recover historical cohorts and audit the census project’s discovery frame, but it does not replace video-level language, topic, or view-weighted measurements. [🤖]

## Linked Claims

- `claim_descriptive_deficit_denominator_problem`
- `claim_descriptive_deficit_infrastructure_constraints`
- `claim_descriptive_deficit_archival_channel_enumeration_is_large_but_selection_biased`

## Cross-References

- **Themes:** [[descriptive_deficit]], [[governance_data_access]]
- **Methods:** [[channel_classification]]
- **Debates:** _(none)_
- **Related sources:** [[rieder_2020]], [[rieder_et_al_2025]], [[bartl_2018]], [[socialblade_docs_2025]]
