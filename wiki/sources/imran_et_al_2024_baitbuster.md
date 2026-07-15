---
source_id: imran_et_al_2024_baitbuster
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "BaitBuster-Bangla: A Comprehensive Dataset for Clickbait Detection in Bangla with Multi-Feature and Multi-Modal Analysis"
authors:
  - "Imran, Abdullah Al"
  - "Shovon, Md Sakib Hossain"
  - "Mridha, M. F."
year: 2024
venue: "Data in Brief 53, 110239"
doi: "10.1016/j.dib.2024.110239"
temporal_scope: "Included videos were published January 1, 2012-August 25, 2023; the paper does not report the API retrieval date, and Mendeley Data version 1 was published September 21, 2023"
themes:
  - cross-linguistic-variation
  - descriptive-deficit
project_modules:
  - taxonomy
  - classification-llm
census_papers:
  - methods-companion
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 29
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Imran, Shovon, and Mridha (2024) — BaitBuster-Bangla

## Full Citation

Imran, Abdullah Al, Md Sakib Hossain Shovon, and M. F. Mridha. 2024.
"BaitBuster-Bangla: A Comprehensive Dataset for Clickbait Detection in
Bangla with Multi-Feature and Multi-Modal Analysis." *Data in Brief*
53:110239. https://doi.org/10.1016/j.dib.2024.110239

This is the peer-reviewed, open-access *Data in Brief* data article,
not merely the October 2023 arXiv preprint; the associated dataset was
released separately as Mendeley Data version 1 under DOI
`10.17632/3c6ztw5nft.1` (pp. 1-2, 8). [🤖]

## One-Sentence Contribution

The paper releases a 253,070-video dataset from a curated set of Bangla
YouTube channels, combining video and channel identifiers, text,
thumbnail URLs, engagement counts, channel-level clickbait labels, a
10,000-video human-labeled subset, and model-generated pseudo-labels
(pp. 1-3, 7). [🤖]

## Research Question

The data article asks how a large, reusable Bangla YouTube corpus can
support clickbait detection in a low-resource language through textual,
visual-link, metadata, engagement, human-label, and model-label features
(pp. 1-3). [🤖]

## Data, Sample, Geography, and Period

- **Data:** The release contains 253,070 unique video records and 18
  columns: seven metadata fields, two raw primary-text fields, two
  processed text fields, four engagement fields, and three label fields
  (pp. 3-4, 7; Mendeley Data v1 release audit, 2026-07-15). [🤖]
- **Channel denominator:** The abstract says 58 Bangla channels, but the
  specifications table, labeling section, repository description, and
  released data identify **54** channels: 28 classified as non-clickbait
  and 26 classified as clickbait (pp. 1-2, 4; Mendeley Data v1 release
  audit, 2026-07-15). [🤖]
- **Selection frame:** The authors call these “popular” Bangla channels
  and say the two channel classes were determined through content
  analysis, but they do not report a popularity threshold, candidate
  universe, recruitment list, or inclusion/exclusion protocol (pp. 2,
  4). [🤖]
- **Geography and language:** The unit is a curated Bangla-language
  channel set, not a probability sample of Bangladesh, West Bengal,
  Bengali speakers, or all Bengali-language YouTube (pp. 1-2, 4). [🤖]
- **Period:** The paper does not state an API retrieval date. The public
  release contains upload timestamps from January 1, 2012 through August
  25, 2023, and Mendeley Data version 1 was published September 21, 2023
  (Mendeley Data v1 release audit, 2026-07-15; p. 8). [🤖]

## Methods

The authors combined the official YouTube public API with Selenium,
Requests, and BeautifulSoup4 to iterate through the selected channels
and collect available video metadata, engagement statistics, primary
text, and thumbnail URLs; raw data were stored in partitioned Parquet
files (p. 4). [🤖]

Their standardization pipeline removed HTML and other text noise,
dropped observations with identical titles and descriptions, and used
fuzzy string matching to remove channel names and descriptors from
titles and descriptions, producing `title_debiased` and
`description_debiased` (p. 4). [🤖] The released corpus contains 253,070
unique video IDs and no remaining exact duplicate raw title-description
pairs, consistent with that stated exact-deduplication operation
(Mendeley Data v1 release audit, 2026-07-15). [🤖]

The initial `auto_labeled` outcome was propagated from channel-level
classifications: every video from 28 channels was labeled non-clickbait
and every video from 26 channels clickbait (p. 4). [🤖] One volunteer
annotator then labeled a stratified sample of 10,000 videos, which the
authors split 60/20/20 for model training, validation, and testing
(pp. 4-5, 7). [🤖]

The modeling stage used only `title_debiased`, despite the release being
described as multimodal. The authors fine-tuned MiniLM-L12-v2,
mpnet-base-v2, and xlm-r-multilingual-v1 with contrastive learning, then
selected mpnet-base-v2 to generate `ai_labeled` pseudo-labels for the
full corpus (pp. 4-7). [🤖]

No row-level Bangla language-detection model, native-speaker language
audit, code-switching rule, or inter-annotator agreement statistic is
reported. “Bangla” is therefore established through the curated-channel
frame and API/search setup rather than a documented video-level language
validation procedure (pp. 2, 4). [🤖]

## Main Findings

1. The public release has 29,312 clickbait and 223,758 non-clickbait
   records under channel-propagated `auto_labeled`, compared with 45,055
   clickbait and 208,015 non-clickbait records under the chosen model’s
   `ai_labeled` pseudo-labels (p. 7). [🤖]
2. The human-labeled subset contains 5,644 clickbait and 4,356
   non-clickbait records; the remaining 243,070 records, or 96.05% of the
   full corpus, have no human label (p. 7; Mendeley Data v1 release
   audit, 2026-07-15). [🤖]
3. On the authors’ held-out split, the three models report test accuracy
   from .985 to .990, while performance falls to .787-.805 on an
   external 3,004-entry Bangla clickbait dataset (pp. 5-6). [🤖]
4. The released data have no nulls in the 17 fields other than
   `human_labeled`; this is a property of the release, not evidence that
   YouTube itself exposes all engagement measures without selection or
   measurement problems (Mendeley Data v1 release audit, 2026-07-15).
   [🤖]

## Limitations / Scope Conditions

The 54-channel release is a purposively curated task dataset. It has no
known inclusion probability and cannot estimate Bengali YouTube’s
channel count, video count, topic mix, prevalence of clickbait, view
share, or attention distribution (pp. 2, 4). [🤖]

The paper’s repeated claim that preprocessing “removed bias” is too
strong for the procedure shown. Fuzzy removal of channel identifiers
can reduce direct channel leakage, but the paper provides no audit of
residual stylistic leakage, false removals, content imbalance, or
generalization to unselected channels (pp. 1, 4). [🤖]

Channel-level auto-labeling makes the initial target partly a channel
identity classification task rather than independent video-level
clickbait judgment. The single volunteer annotator and absence of an
annotation handbook, duplicate coding, or reliability statistic further
limit the status of the 10,000 labels as ground truth (pp. 4, 7). [🤖]

The abstract’s 58-channel claim conflicts with every recoverable
denominator in the method and released data, all of which resolve to 54;
analyses should use 54 unless the authors release four additional
channels or a correction (pp. 1-2, 4; Mendeley Data v1 release audit,
2026-07-15). [🤖]

Although `dislikeCount` is included as a complete engagement field and
is positive for many records in the release, the paper does not explain
whether that value came from the official API, web automation, an
estimate, or an earlier snapshot. It should not be treated as a
self-validating public-API measure (pp. 3-4; Mendeley Data v1 release
audit, 2026-07-15). [🤖]

## Temporal Scope

The dataset describes videos uploaded from 2012 through August 2023 and
was assembled no later than its September 2023 repository release. It
therefore spans pre-Shorts and Shorts-era uploads but does not document
format, historical collection snapshots, deleted videos, or when
engagement counts were observed (pp. 3-4, 7-8; Mendeley Data v1 release
audit, 2026-07-15). [🤖]

## Key Quotes

No direct quotations are reproduced. The source’s claims are
paraphrased above because the most important verification issue is a
numerical contradiction between the abstract and the method/release.

## Relation to This Project

- **Methods companion:** The source is a useful negative and positive
  design case: it shows the value of a released non-English corpus while
  also showing why channel selection, language validation, label level,
  missingness, and denominator consistency must be audited separately.
  [PROJECT] [🤖]
- **Paper 1 (attention economy):** It cannot benchmark Bengali view
  share or clickbait prevalence because the channels were purposively
  selected and the clickbait class has no population denominator.
  [PROJECT] [🤖]
- **Paper 2 (mobility):** The upload dates could support within-corpus
  historical description, but the release is not designed for channel
  entry, exit, or mobility inference. [PROJECT] [🤖]
- **Later studies:** The corpus is relevant to `study5-cross-language`
  as evidence of Bangla-specific research infrastructure, not as a
  representative description of Bengali YouTube. [PROJECT] [🤖]

## Linked Claims

- `claim_cross_linguistic_curated_corpora_do_not_identify_prevalence`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[descriptive_deficit]]
- **Methods:** [[channel_classification]]
- **Debates:** _(none)_
- **Related sources:** [[mcgrady_2025]], [[ribeiro_west_2021]]
