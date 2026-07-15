---
source_id: daoudi_awais_2026
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Engaging Science: Audience Perceptions of Informal Science Communication on Arabic YouTube Channels"
authors:
  - "Daoudi, Omar"
  - "Awais, Muhammad"
year: 2026
venue: "Journal of Science Communication"
doi: "10.22323/167220251230131845"
temporal_scope: "Arabic-script comments on videos posted from May 2015 through May 2025; channel-level counts reported as of May 2025"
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
  machine_extracted: 30
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Daoudi and Awais (2026) — Arabic YouTube Science Communication

## Full Citation

Daoudi, Omar, and Muhammad Awais. 2026. “Engaging Science: Audience
Perceptions of Informal Science Communication on Arabic YouTube
Channels.” *Journal of Science Communication* 25(2): A04.
https://doi.org/10.22323/167220251230131845. Corrected reference list
documented in the April 20, 2026 erratum,
https://doi.org/10.22323/392620260319172823.

## One-Sentence Contribution

The paper offers a large comment-level description of three purposively
chosen Arabic-language science channels, but its one-channel-per-style
design cannot separate communication style from channel, presenter,
topic mix, or audience composition (pp. 5–7, 17). [🤖]

## Research Question

The study asks whether humorous Arabic-language science videos elicit
more positive emotion but less cognitive elaboration than academic or
conversational videos, and how scientific topic and style relate to
confusion, admiration, amusement, and anger in comments (p. 5). [🤖]

## Data, Sample, Geography, and Period

- **Data:** The authors collected public comments from videos on
  `@Da7ee7`, `@NidhalG`, and `@Espitalia`, retaining Arabic-containing
  comments after removing duplicates, spam, and non-Arabic comments
  (pp. 6–7). [🤖]
- **Sample:** The initial corpus contained approximately 742,015
  comments; the final corpus contained 718,558 comments across 665
  videos, a reported removal of 23,457 comments or about 3.16% of the
  initial corpus (p. 6). [🤖]
- **Channel balance:** `@Da7ee7` contributes 544,791 comments (75.82%
  of the final corpus), `@Espitalia` 98,345 (13.69%), and `@NidhalG`
  75,422 (10.50%); the authors later draw 75,422 comments per style for
  a balanced analysis of 226,266 comments (pp. 7–8). [🤖]
- **Language and geography:** The operational inclusion rule is Arabic
  text in comments. The study does not observe commenter country,
  residence, demographics, or whether commenters are representative of
  viewers, so “Arabic-speaking audience” should not be converted into a
  MENA population estimate (pp. 6–8, 17). [🤖]
- **Period:** Comments correspond to publicly accessible videos posted
  between May 2015 and May 2025; the three channels’ headline metrics
  are reported as of May 2025 (p. 6). [🤖]

## Sampling Frame and Denominator

The channel frame is purposive and theoretical, not probability-based.
The authors identify other Arabic science channels but state that the
absence of a systematic database of the ecosystem prevents
comprehensive sampling; they choose three long-running, high-engagement
channels with visibly different formats (pp. 5–6). [🤖]

The denominator for the paper’s empirical distributions is the set of
retained Arabic-containing comments collected from the selected
channels—not all comments, all viewers, all Arabic-language science
videos, all Arabic-language channels, or all Arabic YouTube views
(pp. 6–8). [🤖]

The study calls the video list complete and unbiased after playlist
scraping and `yt-dlp` validation, but that claim applies only within the
three chosen channel cases; it does not make channel selection
representative (pp. 6–7). [🤖]

## Methods

The authors manually reviewed channel playlists, scraped video URLs by
scrolling playlists with Selenium, validated video accessibility with
`yt-dlp`, and retrieved comments with
`youtube-comment-scraper-python` (pp. 6–7). Arabic text was normalized
with Farasa and tokenized with AraNLP (p. 7). [🤖]

For emotion classification, the methods section reports an Arabic NRC
Emotion Lexicon plus AraBERT; the authors report macro precision,
recall, and F1 above .80 on 500 manually labeled comments, but do not
give class-level scores, the number or training of annotators,
intercoder reliability, or a reproducible mapping from model labels to
the paper’s reported emotion categories (pp. 7–9). [🤖]

The methods section says topic modeling used LDA, whereas the results
section says 183 clusters were extracted with BERTopic. The paper does
not reconcile those two model descriptions, report topic-model
hyperparameters, or provide a validation protocol for the topic
clusters (pp. 7, 13). [🤖]

The inferential analysis uses chi-square tests with Bonferroni-adjusted
pairwise comparisons and multinomial logistic regression, including a
balanced comment subsample (pp. 7–12). The reported models treat
comments as analysis units; the paper does not report clustered or
multilevel adjustment for comments nested within videos and channels
(pp. 7–12). [🤖]

## Main Findings

1. In the balanced sample, approval accounts for 60.9% of academic,
   64.2% of conversational, and 70.0% of humorous-channel comments;
   amusement is 0.7%, 0.9%, and 1.6%, respectively (p. 11). [🤖]
2. The authors report a significant association between style and
   emotion in the unbalanced analysis, with academic and conversational
   comments containing proportionally more anger and confusion than
   humorous-channel comments (p. 8). [🤖]
3. Their hypothesis receives only partial support: humorous-channel
   comments are more positive, but the authors’ cognitive-emotion proxy
   is not lower for the humorous channel and is reported as 12.76%,
   compared with 11.36% for the academic channel and 10.92% for the
   conversational channel (pp. 11–13). [🤖]
4. The paper reports that cosmology, future technologies, artificial
   intelligence, genetic engineering, and science–religion topics draw
   comparatively more mixed emotional responses, while medicine draws
   more approval and admiration (pp. 13–14). [🤖]
5. These are associations among comments from three channel cases. The
   design does not identify a causal effect of humor, academic tone, or
   topic on audience response (pp. 5–7, 17). [🤖]

## Internal Reporting Tensions

- The May 2025 channel descriptions report 218, 387, and 189 videos
  (794 total), while the analytic table reports 303, 241, and 121
  videos (665 total) in a different channel order. The text does not
  explain how the headline channel totals relate to the analytic video
  counts (pp. 6–7). [🤖]
- The methods specify eight NRC emotions—joy, trust, fear, surprise,
  sadness, disgust, anger, and anticipation—but the reported tables use
  categories including approval, admiration, amusement, annoyance,
  caring, confusion, positive, and negative without a complete mapping
  between the two label systems (pp. 7–9). [🤖]
- Table 4 reports higher admiration and confusion proportions for the
  humorous channel than for the academic channel, while the surrounding
  prose says post-hoc comparisons found academic videos had higher
  admiration and confusion than humorous or conversational videos. The
  discrepancy should be resolved before treating that contrast as a
  confirmed result (pp. 10–12). [🤖]
- The regression table reports negative humorous-style coefficients for
  amusement and confusion relative to approval, but the prose describes
  humor as predicting higher positive emotions. Because the table does
  not clearly state the style reference category and compares each
  emotion against approval, it does not by itself establish the
  cross-style direction claimed in the prose (pp. 11–12). [🤖]

## Limitations / Scope Conditions

The authors explicitly characterize the design as descriptive,
exploratory, illustrative, and not statistically generalizable to the
Arabic science-communication ecosystem (p. 5). They also acknowledge
that one channel represents each style and call for multiple channels
per style to disentangle style from channel-specific effects (p. 17).
[🤖]

The design additionally confounds style with presenter identity,
channel history, topic domain, audience composition, and scale. A
three-channel comparison can document differences across these cases,
but not attribute those differences to style alone (pp. 6–7, 17).
[🤖]

Commenters are a selected subset of viewers, and comment counts are not
view counts, audience shares, or unique-person measures. The study does
not estimate the fraction of Arabic YouTube views, channels, videos, or
science attention represented by its cases (pp. 6–8). [🤖]

The authors note that computational sentiment and emotion analysis may
miss contextual nuance and recommend interviews or focus groups as
complements (p. 17). [🤖]

## Temporal Scope

The data span videos posted from May 2015 through May 2025, crossing
the 2019 recommendation changes and the introduction of Shorts. The
paper pools the period and does not estimate temporal change, so the
reported comment associations should not be treated as a current-only
snapshot or a stable decade-long effect (pp. 6–8). [🤖]

## Key Quotes

> “The intention is not to produce statistically generalizable claims
> about the entire Arabic science communication ecosystem” (p. 5).
> [🤖]

> “Each communication style is represented by a single channel”
> (p. 17). [🤖]

## Relation to This Project

- **Methods companion:** A useful negative design example for why
  channel selection, comment selection, clustering, label validation,
  and the distinction between comments and viewers must be stated
  explicitly. [PROJECT]
- **Paper 1 (attention economy):** It supplies no estimate of platform
  attention concentration or Arabic view share; comment volume inside
  three selected channels cannot benchmark either quantity. [PROJECT]
- **Paper 2 (mobility):** No direct relevance. [PROJECT]
- **Study 5 (cross-language):** It adds content-specific Arabic
  evidence while showing why the Census should separate language from
  geography and population prevalence from within-case comment
  distributions. [PROJECT]

## Linked Claims

- `claim_descriptive_deficit_denominator_problem`

## Cross-References

- **Themes:** [[cross_linguistic_variation]], [[descriptive_deficit]]
- **Methods:** _(none)_
- **Debates:** _(none)_
- **Related sources:** [[mcgrady_2023]], [[mcgrady_2025]],
  [[albadi_et_al_2022]]
