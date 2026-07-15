---
source_id: santini_et_al_2023
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Recommending Instead of Taking Down: YouTube Hyperpartisan Content Promotion amid the Brazilian General Elections"
authors:
  - "Santini, Rose Marie"
  - "Salles, Débora"
  - "Mattos, Bruno"
year: 2023
venue: "Policy & Internet"
doi: "10.1002/poi3.380"
temporal_scope: "205 anonymous Brazilian homepage visits from August 23-November 1, 2022; recommended-video availability checked in February 2023"
themes:
  - recommendation-radicalization
  - news-ecosystem
  - cross-linguistic-variation
project_modules:
  - public-affairs
  - taxonomy
census_papers:
  - methods-companion
  - paper1-attention-economy
  - study3-media-system
  - study5-cross-language
census_relevance: high
verification:
  machine_extracted: 43
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Santini, Salles, and Mattos (2023) - Brazilian Election Recommendations

## Full Citation

Santini, Rose Marie, Débora Salles, and Bruno Mattos. 2023.
"Recommending Instead of Taking Down: YouTube Hyperpartisan Content
Promotion amid the Brazilian General Elections." *Policy & Internet*.
https://doi.org/10.1002/poi3.380.

## One-Sentence Contribution

The article repeatedly audits the anonymous Brazilian YouTube homepage
during the 2022 general election and finds a large visit-level visibility
advantage for the institutional hyperpartisan media group Jovem Pan,
while its design cannot identify the commercial, ideological, supply-side,
or algorithmic mechanism producing that advantage (pp. 6-10). [🤖]

## Research Question

Which Brazilian news sources did YouTube surface to simulated new users
during the 2022 election, how prominently did Jovem Pan appear relative
to other media groups, did recommendations change after public scrutiny,
and what happened to recommended Jovem Pan videos later found
unavailable (pp. 1-2, 6-7)? [🤖]

## Data, Sample, Geography, and Period

- **Audit unit:** The sample contains 205 manual visits to YouTube's
  homepage under anonymous, untrained conditions. These are simulated
  new-user sessions, not 205 registered Google accounts, recruited people,
  or persistent user profiles (pp. 1-2, 6-7). [🤖]
- **Session setup:** For each test, the researchers used Chrome incognito
  mode, ExpressVPN with a random location inside Brazil, no logged-in
  Google account, and no watching or search history. They also state that
  each new user was created and deleted and that the device was formatted
  to remove trace data (p. 6). [🤖]
- **Stage 1:** Eighteen visits occurred from August 23 through August 30,
  2022. The team then paused, issued a preliminary NetLab report, and the
  finding received press coverage on September 13 (pp. 6-7). [🤖]
- **Stage 2:** Another 187 visits occurred from September 15 through
  November 1, two days after the presidential runoff, yielding 205 total
  visits (p. 6). [🤖]
- **Reported subperiods:** Appendix S3 divides the visits into August
  23-30 (n=18), September 15-October 2 (n=82), and October 3-November 1
  (n=105). These sum to 205 and should be preferred to Appendix S3's prose
  typo that calls the first period August 15-30 (Appendix S3, Table 1).
  [🤖]
- **Homepage capture:** On each visit the researchers manually scrolled
  until no new recommendations appeared, then recorded the first Brazilian
  news source, media-group ownership, and Jovem Pan's presence and
  position relative to other Brazilian news channels (p. 6; Appendix S2).
  [🤖]
- **News boundary:** Entertainment, influencer, and sports channels owned
  by media groups were excluded as politically irrelevant. The audit does
  not enumerate a preregistered list of all eligible Brazilian news
  channels or report a discovery-recall check (Appendix S2). [🤖]
- **Jovem Pan video set:** Across the visits, 962 Jovem Pan recommendation
  appearances represented 525 unique videos from 12 official Jovem Pan
  channels. API metadata were later collected for those videos with
  YouTube Data Tools (pp. 7, 9-10). [🤖]
- **Language:** The location and source boundary are Brazilian, but the
  paper does not report a video-level Portuguese-language test or quantify
  recommendation slots, videos, or views by language (pp. 6-10; Appendix
  S2-S3). [🤖]

## Recommendation Denominators

The primary denominator is visits. Jovem Pan appeared somewhere among
Brazilian-news recommendations in 180 of 205 visits (87.8%) and was first
among Brazilian news in 109 visits (53.2%) (pp. 7-9; Appendix S3, Table
1). [🤖]

First among news does not mean first on the entire homepage. Nonnews
videos could precede the recorded first news item, and Appendix S2 gives
an explicit example of this distinction (Appendix S2). [🤖]

The paper does not report the number of total homepage slots or total
Brazilian-news slots inspected. The 962 figure is the numerator of Jovem
Pan recommendation appearances only. Therefore the study cannot estimate
Jovem Pan's share of all homepage recommendations, all news
recommendations, impressions, clicks, watch time, or views (pp. 7-9;
Appendix S2-S3). [🤖]

Media-group percentages also use visits as the denominator and overlap:
more than one group can appear in a visit, so group percentages should not
sum to 100%. The separate first-among-news outcome assigns at most one
group per visit, including visits with no Brazilian news source (Appendix
S3, Table 1). [🤖]

## Methods

The authors describe the design as manual sequential sampling and an
agent-based audit. Sample size was not fixed in advance; testing continued
until the researchers judged the results redundant or saturated, but the
paper does not report a numerical saturation diagnostic or stopping
threshold (p. 6). [🤖]

The standardized sessions reduce ordinary account-history personalization
and provide a controlled view of the cold-start Brazilian homepage.
However, the protocol does not report the number of devices, browser
fingerprint controls, exact timing and spacing of visits, repeated VPN
endpoints, or a technical check that every visit began from an identical
trace-free state (pp. 6-7). [🤖]

The visits are sequential observations of a changing platform and news
environment, not independent draws from a fixed recommender. The election,
news cycle, random within-Brazil location, public release of Stage 1,
activist pressure, court actions, and possible platform changes all vary
over the audit period (pp. 6-8). [🤖]

For institutional comparison, the authors use CNN Brasil as a baseline
because both CNN and Jovem Pan operate round-the-clock news channels and
make their streams freely available on YouTube. They do not match or
adjust the groups on channel count, upload volume, recency, subscribers,
prior demand, watch time, metadata, or other recommendation inputs (pp.
8-9; Appendix S3). [🤖]

For takedowns, the team rechecked the 525 unique recommended Jovem Pan
videos in February 2023 with API metadata and classified the status of
unavailable videos where it could be determined. No formal content
codebook, double coding, or reliability statistic is reported for the
qualitative examples labeled conspiratorial, disinformative, or attacking
political opponents (pp. 7, 9-10). [🤖]

## Main Findings

1. Jovem Pan appeared in 180 of 205 visits (87.8%) and was first among
   Brazilian news in 109 (53.2%). Twelve official Jovem Pan channels
   generated 962 appearances from 525 unique recommended videos (pp.
   7-9). [🤖]
2. In Stage 1, Jovem Pan appeared in 14 of 18 visits (77.8%) and was first
   among news in 10 (55.6%). From September 15 through October 2 it
   appeared in 66 of 82 visits (80.5%) and ranked first in 31 (37.8%).
   From October 3 through November 1 it appeared in 100 of 105 visits
   (95.2%) and ranked first in 68 (64.8%) (Appendix S3, Table 1). [🤖]
3. The article reports a sharper temporary decline from September 15-24,
   when Jovem Pan appeared in 55.2% of visits and was first among news in
   35%, but it does not give that narrower interval's visit count (p. 8).
   [🤖]
4. Election-information banners appeared in 113 of 205 visits (55.1%),
   first on September 15 and last on October 26. Their timing follows the
   Stage 1 publicity but does not by itself identify why YouTube added or
   removed them (p. 8). [🤖]
5. CNN Brasil was the second most frequently present group, appearing in
   125 visits (61%), but was first among news in only 11 (5.4%).
   Bandeirantes appeared in 121 visits (59%) and was first in 11, while
   UOL/Folha appeared in 96 (46.8%) and was first in 12 (5.9%) (p. 9;
   Appendix S3, Table 1). [🤖]
6. The controlled output demonstrates a large Jovem Pan recommendation-
   visibility advantage under the tested cold-start conditions. It does
   not establish that Jovem Pan's institutional status, hyperpartisanship,
   content volume, an undisclosed commercial relationship, or any other
   particular mechanism caused that advantage (pp. 8-11). [🤖]
7. As of February 2023, 34 of 525 unique recommended Jovem Pan videos
   were unavailable (6.5%). Twenty-nine were private and one had been
   removed by YouTube; the paper does not disaggregate the remaining four
   unavailable videos by disposition (p. 10). [🤖]
8. One YouTube removal among 525 recommended Jovem Pan videos is a
   finding about this recommendation-conditioned set, not a takedown rate
   for all Jovem Pan uploads, all content reported to YouTube, all election
   misinformation, or the platform overall (pp. 9-10). [🤖]
9. The 12 observed Jovem Pan channels collectively had more than 23
   million subscribers and 10 billion cumulative views, but those stock
   totals are neither views caused by the audited recommendations nor a
   share of Brazilian or Portuguese-language YouTube attention (p. 7).
   [🤖]

## Institutional Attention Advantage

This study provides unusually direct evidence of an institutional
recommendation advantage: under standardized anonymous Brazilian sessions,
Jovem Pan occupied the first-news position in more than half of all visits,
far above any other named media group (pp. 7-9; Appendix S3). [🤖]

The defensible definition is interface-specific: an institution has a
recommendation advantage when its owned channels appear more often or
earlier than comparator institutions under the same audited user state,
time window, geography, and eligibility rules. The outcome should be named
as visit incidence or rank, not as views, watch time, audience reach, or
platform share. [PROJECT]

The study does not estimate a generic institutional attention premium.
There is one focal group, institutional types are not randomized, and the
CNN comparison is only qualitatively matched. A broader premium would
require a preregistered institution taxonomy, a larger comparison set,
slot- or impression-level exposure, repeated windows, and adjustment or
randomization for supply and demand differences. [PROJECT]

## Takedown Interpretation

Unavailable, private, uploader-deleted, and platform-removed are different
states. The paper establishes 34 unavailable videos, 29 private videos,
and one YouTube removal, while leaving four unavailable cases
undisaggregated (p. 10). [🤖]

The denominator is additionally selected twice: a video must come from a
Jovem Pan channel and must have appeared in the audit. The result cannot
show how often YouTube removes comparable content from other groups or
how moderation differs for recommended versus nonrecommended uploads
(pp. 7, 9-10). [🤖]

## Limitations / Scope Conditions

- The sessions isolate untrained anonymous homepages, not logged-in,
  subscribed, returning, mobile, or behaviorally personalized users (pp.
  6-7). [🤖]
- Manual sequential sampling was nonprobabilistic and not preregistered;
  the paper reports neither a fixed visit schedule nor uncertainty
  intervals that account for time clustering and changing news supply
  (p. 6). [🤖]
- Session independence is plausible but not demonstrated technically.
  Incognito mode and device resets reduce persistence, yet the protocol
  does not document browser fingerprinting, device count, or verification
  of clean state between all 205 visits (pp. 6-7). [🤖]
- The post-publicity change is a before/after pattern, not a randomized
  intervention. It is simultaneously exposed to election stages, media
  coverage, activist pressure, legal events, supply changes, and platform
  updates, so causal attribution to the September report is unsupported
  (pp. 6-8). [🤖]
- The CNN comparison does not rule out upload volume, recency, channel
  portfolio size, prior popularity, viewer demand, or other input signals
  as explanations for the Jovem Pan difference (pp. 8-9). [🤖]
- The absence of an all-slot denominator prevents a recommendation-share
  estimate; visit incidence and first-news rank are the supported outcomes
  (Appendix S2-S3). [🤖]
- The qualitative content discussion demonstrates examples but not the
  prevalence of toxicity or misinformation across all 525 videos (pp.
  9-10). [🤖]
- The audit is Brazil-specific and does not test language directly, so it
  cannot benchmark Portuguese-language recommendation rates, view share,
  or global platform composition (pp. 6-10). [🤖]
- Appendix S2 captions label two election-period screenshots as September
  30 and October 27, 2023, although the methods, results, figure captions,
  and Appendix S3 place the experiment in 2022. These are best treated as
  appendix date typos (pp. 6-9; Appendix S2-S3). [🤖]

## Temporal Scope

The main audit spans the official 2022 Brazilian campaign and ends two
days after the October 30 runoff; video availability was checked in
February 2023. It is a post-2019, pre-current-homepage snapshot and the
authors note that YouTube changed history-disabled homepage behavior in
2023 (pp. 6-7, 10). [🤖]

## Key Quotes

No direct quotation is needed. The contribution rests on the visit,
ranking, recommendation-appearance, unique-video, and availability
denominators reported above. [🤖]

## Relation to This Project

- **Methods companion:** Provides a strong template for separating
  visits, first-news rank, item appearances, unique videos, and later
  availability, alongside a warning that repeated sessions need explicit
  independence and timing diagnostics. [PROJECT]
- **Paper 1 (attention economy):** Supplies a controlled institutional
  visibility outcome but not a view-weighted or platform-wide institutional
  attention premium. [PROJECT]
- **Paper 2 (mobility):** The within-campaign stages show changing
  recommendation position, but they are too short and confounded to
  estimate durable institutional rank mobility. [PROJECT]
- **Study 3 (media system):** Strong evidence that platform curation can
  reorder institutional news visibility relative to the underlying media
  landscape during an election. [PROJECT]
- **Study 5 (cross-language):** A valuable Brazilian-interface case whose
  location should not be mistaken for a Portuguese-language sample.
  [PROJECT]

## Linked Claims

None. The source supports a high-value bounded finding, but its
nonprobability sequential design and unresolved mechanism do not justify a
new platform-wide or causal claim.

## Cross-References

- **Themes:** [[recommendation_radicalization]], [[news_ecosystem]], [[cross_linguistic_variation]]
- **Methods:** [[recommendation_audit]]
- **Debates:** [[filter_bubble_evidence]], [[pre_2019_vs_post_2019_algorithm]]
- **Related sources:** [[haroon_et_al_2023]], [[huang_yang_2024]], [[reveilhac_2024]], [[ribeiro_veselovsky_west_2023]]
