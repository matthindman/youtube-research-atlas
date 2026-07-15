---
source_id: dong_et_al_2025
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Characterizing Persuasion Patterns in Climate Discourse on Brazilian Portuguese YouTube Videos"
authors: [Wenchao Dong, Marcelo Sartori Locatelli, Virgilio Almeida, Meeyoung Cha]
year: 2025
venue: "International Conference on Information Technology for Social Good (GoodIT '25)"
doi: "10.1145/3748699.3749799"
temporal_scope: "Videos published January 1, 2019-May 1, 2025; metadata and engagement-metric snapshot date not separately reported"
themes: [cross-linguistic-variation, descriptive-deficit]
project_modules: [classification-llm, discovery-completeness, taxonomy]
census_papers: [methods-companion, study5-cross-language]
census_relevance: high
verification:
  machine_extracted: 34
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Dong et al. (2025) — Brazilian Portuguese Climate Discourse

## Full Citation

Dong, Wenchao, Marcelo Sartori Locatelli, Virgilio Almeida, and Meeyoung
Cha. 2025. “Characterizing Persuasion Patterns in Climate Discourse on
Brazilian Portuguese YouTube Videos.” In *International Conference on
Information Technology for Social Good (GoodIT '25)*, September 3–5,
2025, Antwerp, Belgium. New York: ACM, 6 pages.
https://doi.org/10.1145/3748699.3749799.

## Publication Status

The PDF identifies the work as a paper in the peer-reviewed GoodIT '25
conference proceedings, supplies ACM ISBN and DOI information, and gives
the September 3–5, 2025 conference dates; it should be treated as a
published conference paper rather than a preprint (p. 1). [🤖]

## One-Sentence Contribution

The paper builds a large, topic-specific Brazilian Portuguese YouTube
corpus and associates automatically classified persuasion strategies
with view-normalized likes and comments, while also exposing how much a
language-specific corpus depends on successive retrieval and filtering
choices (pp. 1, 3-5). [🤖]

## Research Question

The study asks which persuasion strategies appear in Brazilian
Portuguese climate videos, how those strategies are associated with
likes and comments per view, and how persuasion varies across climate
topics and creator-channel clusters (pp. 1-2, 3-5). [🤖]

## Data, Sample, Geography, and Period

- **Retrieval frame:** The authors queried the YouTube Data API v3
  `search.list` endpoint with 65 Portuguese climate terms assembled
  from prior work and climate glossaries, ordered results by relevance,
  and set preferred language to Brazilian Portuguese and preferred
  location to Brazil (pp. 2-3). [🤖]
- **Period:** Queries covered videos published January 1, 2019 through
  May 1, 2025; the paper does not separately report the API collection
  date or the date on which cumulative engagement metrics were observed
  (p. 3). [🤖]
- **Initial candidate set:** Each query returned about 24,000 videos on
  average, and deduplication across queries left 1,236,148 unique videos
  (p. 3). [🤖]
- **Language filter:** fastText language identification retained
  458,276 videos classified as Portuguese, or 37.1% of the deduplicated
  candidate set by calculation from the reported counts; the paper does
  not specify which video text fields were passed to fastText (p. 3).
  [🤖]
- **Topic filter:** GPT-4.1-mini-2025-04-14, run at temperature zero,
  retained 244,593 videos classified as explicitly related to climate
  change, or 53.4% of the Portuguese subset by calculation from the
  reported counts (p. 3). [🤖]
- **Complete-case filter:** Excluding records missing view, like, or
  comment counts removed 17,434 climate-classified videos and produced
  the final 227,159-video analytic sample (p. 3). [🤖]
- **Units:** Retrieval, filtering, attention concentration, persuasion,
  and topic analyses use videos; channel clustering uses channels but
  the paper does not report the number of unique or eligible channels
  (pp. 3-5). [🤖]
- **Geography:** “Brazilian Portuguese” is an operational retrieval
  frame combining locally curated terms, API preferences, and a
  Portuguese classifier; it is not a demonstrated country-of-uploader
  or country-of-viewer measure (pp. 2-3, 5). [🤖]

### Corpus Funnel and Denominators

| Stage | Reported videos | Share of prior stage | What the denominator is |
|---|---:|---:|---|
| Deduplicated retrieval | 1,236,148 | — | Unique results returned across 65 relevance-ranked climate queries |
| fastText Portuguese | 458,276 | 37.1% | Deduplicated retrieved videos |
| LLM climate-relevant | 244,593 | 53.4% | fastText-retained Portuguese videos |
| Complete engagement metadata | 227,159 | 92.9% | LLM-retained climate videos |

The percentages above are calculations from the paper's counts, not
reported estimates of recall or platform coverage (p. 3). [🤖]

## Methods

The authors collected video ID, title, description, publication time,
view/like/comment counts, transcript when available, channel ID and
title, duration, and tags. They use fastText for language filtering and
GPT-4.1-mini for climate relevance (p. 3). [🤖]

For persuasion, gpt-4o-mini-0718 receives title, description, and
transcription when available, plus definitions and five examples for
each of ten strategy labels. Against consensus annotations by two
authors on 100 randomly sampled videos, the paper reports 90.6%
accuracy; it also reports similar label distributions with and without
transcripts (pp. 3-4). [🤖]

The engagement outcomes are like count divided by views and comment
count divided by views. The authors compare videos with and without
each persuasion label using t-tests; this identifies bivariate
associations and does not isolate causal effects of message strategy
(pp. 3-4, 5-6). [🤖]

BERTopic applied to titles yields 25 topics that native speakers label
from sampled videos and representative keywords. For channels,
tube2vec-con averages embeddings of each eligible channel's latest 50
video titles and descriptions; UMAP and KMeans produce six manually
labeled channel clusters, with cluster count selected using an elbow
method and silhouette score (pp. 4-5). [🤖]

## Main Findings

1. The final corpus contains 3.87 billion cumulative views, with mean
   views of 17,058 and median views of 147; 1.8% of sampled videos
   account for 90% of views, while 6.8% account for 90% of comments
   (p. 3). [🤖]
2. Logical appeal is the most frequent persuasion label at 48.2% of
   videos, followed by common ground at 38.1%, authority at 36.7%, and
   emotional appeal at 36.5%; labels are not mutually exclusive
   (pp. 3-4). [🤖]
3. Logical appeal, statistical evidence, and authority are associated
   with lower like and comment ratios, whereas moral appeal, emotional
   appeal, and reciprocity are associated with higher ratios in the
   paper's unadjusted t-test comparisons (p. 4). [🤖]
4. As a concrete comparison, authority-labeled videos average an 8.00%
   like ratio and 1.38% comment ratio versus 8.97% and 2.37% among
   videos without that label; moral-appeal videos average 9.61% and
   2.26% versus 8.13% and 1.89% without it (p. 4). [🤖]
5. The 25 title-derived topics include climate policy, environmental
   processes, activism, DIY, music, and religion. “Be the change” has
   the highest reported like and comment ratios, while COP summits sit
   among the least engaging topics on both measures (p. 4). [🤖]
6. The six channel clusters are news, policy, energy companies,
   sustainability and eco-friendly living, DIY, and weather/climate
   reporting. The paper describes news and policy as the largest
   clusters, but does not report channel counts needed to audit that
   comparison (p. 5). [🤖]
7. Sustainability/eco-friendly-living channels use more emotional,
   moral, and common-ground strategies and have the highest reported
   like ratio (12.17%) and second-highest comment ratio (3.82%) among
   the six clusters (p. 5). [🤖]

## Limitations / Scope Conditions

- The 65-query retrieval frame is purposive and relevance-ranked. The
  paper supplies no probability inclusion rule, Search API recall
  audit, per-query cap procedure, or comparison against a platform-wide
  Brazilian Portuguese denominator (pp. 2-3). [🤖]
- API preferred-language and preferred-location settings maximize
  retrieval relevance but do not verify language, uploader country, or
  audience country; the authors acknowledge possible out-of-context
  records (p. 5). [🤖]
- Language and climate classifiers reduce obvious false positives, but
  no accuracy, recall, class balance, or human-validation result is
  reported for either filter. Only the persuasion classifier receives a
  reported 100-video validation (pp. 3-4). [🤖]
- Complete-case exclusion can change the analytic sample if missing or
  disabled engagement fields are associated with video type. The paper
  reports the count removed but not its composition (p. 3). [🤖]
- Engagement ratios are not exposure probabilities in a behavioral
  sense: cumulative public counts do not establish that the same users
  supplied the numerator and denominator, and the t-tests do not adjust
  for topic, age, channel, audience, or other confounders (pp. 3-4).
  [🤖]
- The authors explicitly characterize the results as correlational,
  state that engagement metrics may not reflect psychological motives,
  and do not fact-check the underlying videos (pp. 5-6). [🤖]
- The channel analysis lacks a channel denominator and an explicit
  definition of eligibility, so the six clusters describe the analyzed
  channel representation rather than the distribution of all Brazilian
  Portuguese channels (p. 5). [🤖]

## Temporal Scope

The upload window begins after YouTube's major 2019 recommendation-
system changes and extends into the Shorts era through May 1, 2025.
Because the analysis pools the six-year window and the metadata
snapshot date is unspecified, it cannot distinguish temporal changes in
persuasion, attention, or metric accumulation (pp. 3, 6). [🤖]

## Key Quotes

No direct quotations were extracted; the card uses page-cited
paraphrases to avoid overstating the paper's retrieval and causal
claims.

## Relation to This Project

- **Methods companion:** [PROJECT] The explicit corpus funnel is a
  useful reporting model, while its missing search-recall and channel-
  denominator information identifies diagnostics the Census should add.
  [🤖]
- **Paper 1 (attention economy):** [PROJECT] The within-corpus 90%-of-
  views statistic is a relevant topical benchmark, but it must not be
  compared to platform-wide concentration without matching units,
  windows, and retrieval frames. [🤖]
- **Paper 2 (mobility):** [PROJECT] No direct contribution.
- **Later studies:** [PROJECT] For study5-cross-language, this is a
  strong Brazilian Portuguese topic case and a caution against
  conflating language, retrieval preference, and national geography.
  [🤖]

## Linked Claims

- `claim_cross_linguistic_retrieval_and_language_filters_define_estimand`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[descriptive_deficit]]
- **Methods:** [[channel_classification]]
- **Debates:** _(none)_
- **Related sources:** [[mcgrady_2023]], [[mcgrady_2025]], [[rieder_et_al_2025]]
