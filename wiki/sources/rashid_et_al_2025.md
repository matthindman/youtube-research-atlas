---
source_id: rashid_et_al_2025
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Live and mediated user engagements: A comparative dataset from two Bengali audio-story based youtube channels"
authors:
  - "Rashid, Mohammad Harun Or"
  - "Jubaer, Md Tanbeer"
  - "Chowdhury, Barisha"
  - "Islam, Md Minhazul"
year: 2025
venue: "Data in Brief 58: 111219"
doi: "10.1016/j.dib.2024.111219"
temporal_scope: "Internally inconsistent: abstract reports July 2022-February 2024; detailed data section reports January 2023-March 2024"
themes:
  - cross-linguistic-variation
  - descriptive-deficit
  - governance-data-access
project_modules:
  - taxonomy
  - api-compliance
census_papers:
  - methods-companion
  - paper1-attention-economy
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 30
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Rashid et al. (2025) — Live and Mediated Bengali Audio-Story Engagement

## Full Citation

Rashid, Mohammad Harun Or, Md Tanbeer Jubaer, Barisha Chowdhury, and Md
Minhazul Islam. 2025. "Live and Mediated User Engagements: A Comparative
Dataset from Two Bengali Audio-Story Based YouTube Channels." *Data in
Brief* 58: 111219. https://doi.org/10.1016/j.dib.2024.111219.

## One-Sentence Contribution

The paper releases video metadata, standard comments/replies, live-chat
messages, and machine-assigned language labels for 230 audio-story videos from
Mirchi Bangla and Mir Afsar Ali, enabling bounded comparison of two visible
engagement modes while leaving platform, language-community, audience, and
geographic inference unsupported (pp. 1-5, 8). [🤖]

## Research Question

This is a data-release paper rather than a hypothesis test: it asks how a
corpus combining standard comments with live chat can support later study of
engagement, language use, sentiment, and the contrast between real-time and
post-publication interaction around Bengali audio stories (pp. 1-3). [🤖]

## Data, Sample, Channels, and Period

- **Channels:** The corpus draws from two Bengali audio-story channels,
  Mirchi Bangla (`Ch-1`) and Mir Afsar Ali (`Ch-2`), each described as having
  at least one million subscribers (pp. 2-4). [🤖]
- **Videos:** The release contains 230 audio-story videos: 168 from Mirchi
  Bangla and 62 from Mir Afsar Ali (p. 5, Fig. 1). [🤖]
- **Text records:** The article's principal release counts are 257,497
  standard or "mediated" public comments and 290,548 live-chat messages,
  totaling 548,045 records (pp. 1-3). [🤖]
- **Video attention metadata:** Across the 230 videos, the paper reports
  170.24 million views and 4.19 million likes; the text gives the likes unit as
  millions, while the Fig. 1 legend labels likes as thousands, an unresolved
  unit inconsistency (p. 5, Fig. 1). [🤖]
- **Unique visible participants:** Fig. 1 reports 116.75 thousand unique
  usernames in standard comments and 28.08 thousand in live chat across the
  two channels. These are mode-specific counts, not a deduplicated total of
  people across modes or a viewer denominator (p. 5, Fig. 1). [🤖]
- **Period:** The abstract says July 2022-February 2024, whereas Section 4.3
  says January 2023-March 2024. The paper does not reconcile the two windows,
  so the atlas preserves both rather than selecting one (pp. 1, 5). [🤖]
- **Language and geography:** The channels are selected for Bengali audio
  stories and comments are assigned language categories, but the paper does
  not measure viewer/commenter residence or nationality. The authors'
  Bangladesh institution and the corpus's Bengali framing do not make this a
  sample of Bangladesh-based audiences (pp. 1-3). [🤖]

## Mode Definitions

The authors call standard comments and reactions under already posted videos
"mediated" engagement, on the premise that users can take time to compose
them. They call messages posted during live video "live" engagement, where
interaction is immediate (pp. 2-3). These are interface/timing categories, not
experimental assignments and not measures of passive viewing or total
audience attention. [🤖]

The released `comment_data.csv` retains `video_id`, publication date/time,
text, likes, language, word count, and emoji count. The live-chat file excludes
`video_id` and instead records timestamp, channel, message, language, word
count, and emoji count; consequently, the documented release does not support
direct video-matched live-versus-mediated comparison (pp. 3-4, Tables 2-3).
[🤖]

## Collection and Processing Methods

The authors say video IDs and video information were collected through the
YouTube API using channel information. Standard comments and replies were
collected with the API and a Python program, while live chat was collected
with the YouTube API and Python's `pytchat` library (p. 4). [🤖]

The paper does not specify API endpoints, query dates, video-selection rules,
pagination or stopping rules, quota failures, deleted/unavailable videos,
whether every eligible channel upload was considered, or how replies were
flattened into the standard-comment file. Thus, the claim that the dataset
contains all mediated comments within its window cannot be independently
audited from the methods section (pp. 4, 8). [🤖]

Duplicate records and records with empty comment text were removed after
collection. Author names were transformed with an unspecified "encryption
algorithm," and emoji in `pytchat` live messages were retained as text labels
rather than converted back to glyphs (p. 4). [🤖]

The authors use `Langid` to identify comment language and report five final
categories: Bangla, English, Romanized Bangla/Banglish, Emoji, and
Unidentified. They do not explain how a general language identifier generated
the Romanized-Bangla and Emoji categories, provide a labeled validation set,
or report accuracy by mode/channel; the limitations section acknowledges
possible Langid error (pp. 3-5, 8). [🤖]

An English-language replication of the three CSV files was generated with
Google Sheets' `GOOGLETRANSLATE` function using Bengali (`bn`) as source and
English (`en`) as target. No human translation audit or error estimate is
reported (pp. 4-5). [🤖]

## Descriptive Results and Denominator Audit

1. Mirchi Bangla contributes 168 videos, 116.84 million displayed views,
   172.84 thousand Fig. 1 comments, 69.7 thousand unique standard commenters,
   and 17.62 thousand unique live-chat usernames; Mir Afsar Ali contributes 62
   videos, 53.4 million views, 92.36 thousand Fig. 1 comments, 47.05 thousand
   unique standard commenters, and 10.46 thousand unique live-chat usernames
   (p. 5, Fig. 1). [🤖]
2. Fig. 1's standard-comment total is 265.2 thousand, but the released-corpus
   total stated elsewhere is 257,497. The paper does not explain the 7,703-
   record difference or whether the figure predates duplicate/empty-record
   removal (pp. 2-5, Fig. 1). [🤖]
3. The language-category bars in Fig. 2 sum exactly to 257,497 standard
   comments, but the live-chat bars sum to 286,094 rather than the stated
   290,548, leaving 4,454 live records unreconciled in the language figure
   (pp. 2-3, 5-6, Fig. 2). [🤖]
4. Fig. 2 shows substantial Bangla, English, Romanized Bangla/Banglish, Emoji,
   and Unidentified categories in both modes and channels. These are counts of
   machine-classified messages conditional on the selected videos and captured
   interaction, not language shares of viewers, views, channels, or Bengali
   YouTube (pp. 3-6, Fig. 2). [🤖]
5. The reported median word count is three for live-chat messages and seven
   for standard comments; the 75th percentiles are five and fifteen words,
   respectively. This is a within-corpus descriptive difference and does not
   identify an effect of live interaction because content, timing, users, and
   available videos are not held constant (pp. 5, 7-8, Fig. 3). [🤖]

## Limitations / Scope Conditions

- **Two-channel frame:** The authors explicitly acknowledge that many other
  audio-story channels exist. The corpus cannot estimate Bengali-language
  channel prevalence, upload mix, view share, or platform-wide genre patterns
  (p. 8). [🤖]
- **Comments are not audiences:** Live and standard commenters are visible,
  self-selected participants; neither mode counts passive viewers, and the
  paper does not define overlap between mode-specific username sets (pp. 3-5).
  [🤖]
- **Engagement modes are not exchangeable:** Standard comments are linked to
  videos but live messages are not; the two modes also differ in temporal and
  interface affordances. Raw count or length differences are not causal mode
  effects (pp. 2-4, Tables 2-3). [🤖]
- **Live-chat recall is unknown:** The paper anticipates that `pytchat` missed
  a small number of live messages but provides no benchmark, missing-rate
  estimate, or failure log (p. 8). [🤖]
- **Internal totals need reconciliation:** The two period definitions,
  standard-comment totals, live-message totals, and likes units disagree
  across prose and figures. Analyses should use the deposited file version and
  document row-count reconciliation before treating any article summary as
  definitive (pp. 1-8). [🤖]
- **Automated language/translation uncertainty:** Language classes and English
  translations are not validated, particularly important for short live
  messages, Romanized Bengali, emoji, and code-mixed text (pp. 3-5, 8). [🤖]
- **Privacy claims exceed documentation:** The paper calls user data fully
  de-identified and anonymized but identifies only an unspecified encryption
  method. It does not establish irreversibility, key handling, or whether
  pseudonyms are stable and linkable across modes/files (pp. 3-4, 8). [🤖]

## Temporal Scope

The paper appeared online December 10, 2024 in a 2025 journal volume and
describes a pre-March-2025 public-view-count regime. Its own observation window
is unresolved between July 2022-February 2024 and January 2023-March 2024; no
result should be assigned a narrower period without inspecting the deposited
rows (pp. 1, 5). [🤖]

## Access and Provenance

The dataset is deposited at Mendeley Data DOI `10.17632/7p6k8mrzcr.3` as three
CSV files plus English versions (pp. 2-4). The version-of-record article is
CC BY-NC and was verified through NCBI PMC Cloud record `PMC11719342.1`; its
expected and observed MD5 is `abe95e3fb4234e1193862c518cdd5547`, and the
archived PDF SHA-256 is
`c122dcda424ab5ed3409fcd17a85863b954dd8bafe32429b0c67b323f0958af8`.
[🤖]

## Relation to This Project

- **Methods companion:** This source offers a useful mode-specific schema but
  also a strong example of why deposited-file row counts, figures, observation
  windows, recall, and user-ID construction must be reconciled before reuse.
  [PROJECT]
- **Paper 1 (attention economy):** The 170.24 million captured views describe
  230 selected videos, not Bengali audio-story attention share or a channel-
  population denominator. [PROJECT]
- **Paper 1 (attention economy):** The two channels provide a narrow comparison
  of audio-story attention, not a benchmark for institutional versus
  individual-creator attention premiums. [PROJECT]
- **Study 5 (cross-language):** The language categories are valuable as a
  candidate taxonomy for Bengali, Romanized Bengali, English, and emoji, but
  require validation and cannot benchmark language-level view shares.
  [PROJECT]

## Linked Claims

- `claim_cross_linguistic_bengali_audio_story_corpus_is_two_channel`
- `claim_engagement_live_and_standard_comments_are_distinct_modes`
- `claim_governance_released_dataset_denominators_require_reconciliation`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[descriptive_deficit]],
  [[governance_data_access]]
- **Methods:** _(none yet)_
- **Debates:** _(none)_
- **Related sources:** [[mcgrady_2025]], [[munger_et_al_2025]],
  [[reveilhac_2024]]
