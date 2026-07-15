---
source_id: chowdhury_et_al_2024
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "A Bengali news and public opinion dataset from YouTube"
authors:
  - "Chowdhury, Lomat Haider"
  - "Islam, Salekul"
  - "Shatabda, Swakkhar"
year: 2024
venue: "Data in Brief 52: 109938"
doi: "10.1016/j.dib.2023.109938"
temporal_scope: "Somoy TV videos published June 21, 2017-May 23, 2023; collection initiated May 23, 2023"
themes:
  - cross-linguistic-variation
  - news-ecosystem
  - governance-data-access
project_modules:
  - public-affairs
  - taxonomy
  - api-compliance
census_papers:
  - methods-companion
  - study3-media-system
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 27
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Chowdhury, Islam, and Shatabda (2024) — Bengali YouTube News Dataset

## Full Citation

Chowdhury, Lomat Haider, Salekul Islam, and Swakkhar Shatabda. 2024.
"A Bengali News and Public Opinion Dataset from YouTube." *Data in Brief*
52: 109938. https://doi.org/10.1016/j.dib.2023.109938.

## One-Sentence Contribution

The paper releases a large, privacy-processed corpus of Bengali-language
news-video metadata and visible comments/replies from one Bangladesh-based
channel, Somoy TV, while its single-channel, mixed-retrieval design makes it a
resource for bounded content and participation research rather than evidence
about Bengali YouTube prevalence, view share, audiences, or the news ecosystem
as a whole (pp. 1-5, 7-8). [🤖]

## Research Question

The article is a data paper rather than a hypothesis test: it aims to document
and release a Bengali news and comment corpus that can support later public-
opinion, sentiment, misinformation, and cross-cultural research (pp. 1-2). [🤖]

## Data, Sample, Geography, and Period

- **Data:** The released workbook combines video URL, title, likes, views,
  publication date, hashtags, description, and comment/reply attributes; the
  authors count 15 final fields and provide Bengali and Google-translated
  English versions (pp. 1, 4-5). [🤖]
- **Sample:** The final dataset contains 16,016 distinct Somoy TV news videos
  and an aggregate 762,678 visible comments and replies; the article sometimes
  calls that aggregate "comments," so the paper does not provide a clean
  comment-versus-reply denominator in its summary statistics (pp. 1-3). [🤖]
- **Collection frame:** The authors initially retrieved 22,757 video records,
  did not check duplicate appearances during collection, and later removed
  duplicates to produce the 16,016-video release (pp. 3-5). [🤖]
- **Geography and language:** The source is a Bangladesh-based Bengali news
  channel, Somoy TV; this establishes the corpus language and institutional
  setting, not the residence, nationality, or language identity of commenters
  or viewers (pp. 1-2, 8). [🤖]
- **Period:** Final video publication dates run from June 21, 2017 through May
  23, 2023, and data collection began on May 23, 2023 (pp. 2-4). [🤖]

## Methods

The collection used NodeJS and Puppeteer to control Chrome for URL retrieval
from the Somoy TV channel rather than reporting use of the official YouTube
Data API. The authors first collected sequentially from May 23, 2023 back to
December 27, 2022, then added keyword searches using 19 topic terms/categories
to broaden topical and historical coverage (pp. 2-4). [🤖]

The paper does not report the exact search interface, result-order settings,
scroll or pagination stopping rules, retry logic, collection failure rate,
comment-loading depth, reply expansion procedure, or a comparison against a
channel-wide video denominator. Consequently, neither video recall nor
comment/reply completeness can be calculated from the article (pp. 3-4, 8).
[🤖]

For duplicate videos, the preparation stage retains the later-collected record
on the rationale that it may contain more accumulated views. The study also
converts displayed K/M abbreviations for likes and views into numeric values,
but it does not quantify the resulting rounding error or state a common metric
snapshot date for the older videos (pp. 4-5). [🤖]

The authors separate comments and replies from a compound raw field, replace
comment and reply author names with unique author-count identifiers, sort
videos by publication date, and export the data to Excel (pp. 4-5). [🤖]

The English version was produced with Google Sheets' `GOOGLETRANSLATE`
function from Bengali (`bn`) to English (`en`) for titles, descriptions,
comments, and replies. No human validation, task-specific translation audit,
or error estimate is reported (p. 5). [🤖]

## Main Findings

1. The release supplies 16,016 deduplicated news videos and 762,678 visible
   comments/replies from one large Bengali news channel, spanning nearly six
   years of publication dates (pp. 1-3). [🤖]
2. The dataset includes diverse publisher-assigned/news-search topics, but that
   diversity is partly designed into the corpus by the 19-keyword retrieval
   stage and therefore is not an estimate of the natural topic distribution of
   Somoy TV or Bengali YouTube (pp. 2-4). [🤖]
3. The authors report 1,453 final videos with no captured comments; the paper
   does not separate genuinely comment-free videos from disabled, unavailable,
   unexpanded, or otherwise missed comment threads (p. 6). [🤖]
4. In the released data, 2023 supplies 376,351 captured comments and March
   accounts for 30.7% of the 2023 videos; because collection began in May 2023
   and combines exhaustive recent retrieval with keyword retrieval, these
   patterns are corpus descriptions rather than platform or audience trends
   (pp. 3, 6-7). [🤖]
5. The reported pairwise correlation between displayed video views and likes
   is 0.63, the largest correlation among the numerical attributes shown, but
   the article does not model age, topic, retrieval, or exposure confounding
   and makes no causal claim (p. 7). [🤖]
6. The paper explicitly identifies the single-channel design and lack of
   sentiment labels as limitations, proposing future multi-channel,
   multilingual combination and later sentiment classification (pp. 7-8).
   [🤖]

## Limits on Interpretation

- **Not a Bengali YouTube denominator:** One prominent news channel cannot
  estimate Bengali-language channel counts, upload share, view share, topic
  prevalence, creator structure, or platform-wide attention (pp. 2, 7-8).
  [🤖]
- **Comments are not audience:** Comment authors are a self-selected visible
  participant subset; neither the 762,678 text records nor their sentiment can
  be interpreted as the opinions of all viewers, Bengali speakers, or the
  Bangladeshi public without additional sampling evidence (pp. 1-2, 4-5).
  [🤖]
- **Language is not geography:** Bengali text and a Bangladesh-based publisher
  do not establish where viewers or commenters reside, and translation does
  not make the sample cross-national (pp. 1-2, 5). [🤖]
- **Mixed retrieval changes the estimand:** Sequential retrieval is described
  only for the recent window, whereas keyword retrieval supplies broader
  coverage; topic and year distributions therefore combine two different
  inclusion mechanisms (pp. 3-4). [🤖]
- **Missingness is underdocumented:** Beyond 1,453 videos with no captured
  comments, optional empty hashtag lists, unavailable dislikes, and duplicate
  removal, the article provides no field-level missingness table or retrieval-
  completeness audit (pp. 4-6, 8). [🤖]
- **Public-opinion language is stronger than the design:** The dataset is well
  suited to studying expressions in captured comment threads, but the paper's
  broader public-opinion and increasing-engagement interpretations are not
  identified by this single-channel observational collection (pp. 2-3, 6-7).
  [🤖]

## Temporal Scope

This is a pre-March-2025 public-view-definition dataset and a pre-current-
Shorts-era-benchmark collection. The article does not distinguish Shorts from
regular videos, and its displayed view/like values were collected no later
than May 23, 2023 under the paper's stated collection schedule (pp. 2-5). [🤖]

## Privacy, Access, and Reproducibility

The article states that commenter and reply-author names were replaced with
unique author counts, provides Mendeley Data DOI `10.17632/3c3j3bkxvn.4`, and
asserts compliance with YouTube public-content, redistribution, and scraping
policies (pp. 2, 4-5, 8). It does not provide a reproducible legal/policy
analysis, collection code link, consent procedure, or audit of whether stable
pseudonyms permit linkage across comments (p. 8). [🤖]

The PDF version of record was verified against NCBI's PMC Cloud metadata for
`PMC10762352.1`: the expected MD5 is
`95bd61e1da352427f9eb76f915bfd53f`, and the archived PDF's SHA-256 is
`473c185fe4cfbd880c6e609b9e9226ff384336b1f9fdb53cf1189d81e8c18a25`.
[🤖]

## Relation to This Project

- **Methods companion:** The source is a concrete warning that corpus size
  does not substitute for a documented inclusion probability, retrieval audit,
  or denominator; it also supplies a useful checklist for browser-scrape
  missingness and metric-snapshot documentation. [PROJECT]
- **Paper 1 (attention economy):** The source should not benchmark view shares
  or attention concentration because it observes one channel and does not
  define a complete channel catalog. [PROJECT]
- **Study 3 (media system):** The source offers a bounded Somoy TV news corpus
  and topic vocabulary, but institutional comparisons require additional
  Bengali channels and creator types. [PROJECT]
- **Study 5 (cross-language):** Treat it as evidence about available Bengali
  news/comment data and about gaps in the Bengali-specific literature, not as
  an expected Bengali-language view share or topic distribution. [PROJECT]

## Linked Claims

- `claim_cross_linguistic_bengali_news_corpus_is_single_channel`
- `claim_news_comments_are_participation_not_audience`
- `claim_governance_browser_scrapes_require_recall_audits`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[news_ecosystem]],
  [[governance_data_access]]
- **Methods:** _(none yet)_
- **Debates:** _(none)_
- **Related sources:** [[mcgrady_2025]], [[munger_et_al_2025]],
  [[reveilhac_2024]], [[rieder_et_al_2025]]
