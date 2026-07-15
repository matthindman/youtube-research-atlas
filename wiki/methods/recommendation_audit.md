---
type: method-page
canonical_name: recommendation_audit
title: "Recommendation Audit"
status: machine-draft
method_family: audit
themes_touched:
  - recommendation-radicalization
  - news-ecosystem
  - cross-linguistic-variation
project_modules:
  - public-affairs
last_refreshed: 2026-07-15
verification:
  machine_extracted: 26
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
---

# Recommendation Audit

## What This Method Is

[LIT] Recommendation-audit methods try to observe what the platform
would recommend under specified user conditions, usually by
constructing controlled accounts, scripted histories, or other
repeatable exposure states. In the current atlas, Haroon et al.
(2023) is the canonical exemplar because it uses 100,000 trained sock
puppets to isolate recommendation behavior at scale and then
separates congeniality, extremity, and problematic-channel exposure
as distinct outcomes. Santini et al. add a smaller manual cold-start
variant that repeatedly captures homepage news-source incidence and
rank during an election (Haroon et al. 2023, pp. 1-8; Santini et al.
2023, pp. 6-9). [🤖]

## Where It Has Been Used

[LIT] The method appears directly in Haroon et al., Yu et al., and
Santini et al.;
the latter turns a sock-puppet audit into an intervention by
injecting balanced news videos into watch histories and then
tracking how recommendations and consumption change over time.
Lai et al. contributes measurement infrastructure rather than an
audit design. Santini et al. repeatedly reset anonymous Brazilian
sessions to compare which institutional news groups appeared and ranked
first during the 2022 election (Haroon et al. 2023, pp. 1-8; Yu et al.
2024, pp. 1-8; Santini et al. 2023, pp. 6-9).
[🤖]

| Source | Data | Sample | Key Design Choice | Verified |
|--------|------|--------|-------------------|----------|
| haroon_et_al_2023 | Sock-puppet watch histories, homepage captures, up-next trails, and video slant scores | 100,000 sock puppets; 15,323,930 watched or recommended videos in total; 120,073 channels | Trains five ideological user profiles, distinguishes homepage from up-next recommendations, and tracks problematic-channel exposure separately from ideological extremity | [🤖] |
| yu_et_al_2024 | Sock-puppet watch histories, browser-extension recommendation captures, survey data, and balanced-news intervention videos | 8,600 sock puppets plus 2,142 recruited frequent users (1,188 in final analytic sample) | Uses repeated balanced-news injections to nudge the recommender itself, then compares algorithmic and user nudges in a month-long field setting | [🤖] |
| lai_et_al_2024 | Reddit-YouTube links, video metadata, and 2020 watch histories | 61,883 videos with metadata; 345 respondents and 6,012 political videos in the application | Not an audit by itself, but provides reusable video-level ideology estimates that later audits can plug into exposure measures | [🤖] |
| santini_et_al_2023 | Manually captured anonymous homepages, media-group labels, Jovem Pan video metadata, and later availability status | 205 visits; 962 Jovem Pan appearances representing 525 unique videos from 12 channels | Uses random within-Brazil VPN locations and fresh untrained sessions; distinguishes presence anywhere from first position among Brazilian news | [🤖] |

## Strengths and Assumptions

[LIT] Recommendation audits isolate the platform's output more cleanly
than studies that only observe what real users ended up watching,
because they can hold the training history constant and compare
outputs across user profiles. [🤖]

[LIT] They are also highly reproducible within a given platform
regime: a researcher can re-run the same training design, depth, and
capture rules after a policy or product change to see whether outputs
shift. [🤖]

[LIT] Manual cold-start audits can make an institutional visibility
advantage directly observable without inferring it from realized views.
Santini et al. show why the audit must distinguish visit incidence,
position among eligible news, recommendation appearances, and unique
videos (Santini et al. 2023, pp. 6-9; Appendix S2-S3). [🤖]

[LIT] The method assumes that the simulated user state is meaningful.
Sock-puppet audits are only as good as the training regimen,
login-state choice, and content categories used to stand in for real
users. [🤖]

## Known Weaknesses

[LIT] Audit outputs are exposure opportunities, not realized user
behavior. They usually do not tell us what users clicked, searched
for, skipped, or believed after seeing the recommendation set. [🤖]

[LIT] Many audits are highly sensitive to the period and product
environment they capture. A design that is informative in one
algorithm regime can age quickly after platform changes. [🤖]

[LIT] Training choices, language, geography, device state, and login
status can all shift the results. Haroon et al., for instance, do not
sign the sock puppets into Google accounts because phone
verification at that scale is infeasible (Haroon et al. 2023, pp.
3-4). [🤖]

[LIT] Repeated visits are not automatically independent experimental
units. Santini et al. use incognito sessions, random Brazilian VPN
locations, and device resets, but do not report fingerprint checks,
device count, exact visit timing, or clean-state validation; their visits
also span a changing election and platform environment (Santini et al.
2023, pp. 6-8). [🤖]

[LIT] Audit denominators can silently change the result. Santini et al.
report the share of visits containing Jovem Pan and the first Brazilian
news group, but not the total number of homepage or news slots; their
design therefore supports incidence and rank, not a share of all
recommendations (Santini et al. 2023, pp. 7-9; Appendix S2-S3). [🤖]

## Variants in the Literature

[LIT] The core variants are untrained audits, trained sock puppets,
and real-user or browser-history designs. The current atlas's Haroon
paper is strongest as a trained-sock-puppet middle ground between
construct validity and algorithm isolation. [🤖]

[LIT] Santini et al. represent the untrained manual end of that spectrum:
they simulate anonymous cold-start users rather than registered or
behaviorally trained profiles and repeatedly scroll the full homepage
during a politically salient period (Santini et al. 2023, pp. 6-7;
Appendix S2). [🤖]

[LIT] Another important variant is whether ideology is measured at
the channel or video level. Lai et al.'s video-level estimator
suggests one path for making future audits more fine-grained. [🤖]

## What the Census Project Does Differently

[PROJECT] The Census project can potentially pair audit outputs with
platform-wide composition data, which would make it easier to judge
whether a low-rate audit finding still has large platform-wide reach.
[🤖]

[PROJECT] The research plan also points toward a richer public-affairs
taxonomy than the standard left-right audit setup, which could let
future audits distinguish journalism, commentary, advocacy, and other
content types rather than treating all political content as one pool.
[🤖]

[PROJECT] If the project runs audits, it should combine them with
direct evidence about observed attention or behavior instead of
treating simulated exposure alone as a full account of user
experience. [🤖]

[PROJECT] Institutional recommendation advantages should be defined as
differences in exposure incidence or rank under the same audited state.
They should not be called view or attention premia unless the design also
observes impressions, clicks, watch time, or exposure-adjusted views.
[🤖]

## Open Methodological Questions

- How should recommendation audits model logged-in states,
  subscriptions, and user choice without losing reproducibility?
  [🤖]
- What is the right audit design for post-2022 and Shorts-era
  discovery environments, where homepage, feed, and autoplay
  pathways may have shifted meaningfully? [🤖]
- What reset diagnostics are sufficient to treat repeated anonymous
  visits as independent: fresh profiles, device reimaging, fingerprint
  tests, IP rotation, or randomized parallel devices? [🤖]
- Should visibility be reported per visit, per eligible slot, by rank,
  or by exposure-weighted position, and which denominator best matches
  downstream viewing opportunity? [🤖]

## Cross-References

- **Themes:** [[recommendation_radicalization]], [[news_ecosystem]], [[cross_linguistic_variation]]
- **Related methods:** [[ideology_estimation]]
- **Papers that use this method:** [[haroon_et_al_2023]], [[yu_et_al_2024]], [[lai_et_al_2024]], [[santini_et_al_2023]]
