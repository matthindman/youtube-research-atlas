---
source_id: albadi_et_al_2022
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Deradicalizing YouTube: Characterization, Detection, and Personalization of Religiously Intolerant Arabic Videos"
authors:
  - "Albadi, Nuha"
  - "Kurdi, Maram"
  - "Mishra, Shivakant"
year: 2022
venue: "Proceedings of the ACM on Human-Computer Interaction 6(CSCW2), Article 505"
doi: "10.1145/3555618"
temporal_scope: "API collection in September 2019; personalized audit after nine weeks of profile training; availability recheck in September 2021"
themes:
  - recommendation-radicalization
  - cross-linguistic-variation
  - descriptive-deficit
project_modules:
  - denominator
  - discovery-completeness
  - classification-llm
  - public-affairs
census_papers:
  - methods-companion
  - study3-media-system
  - study5-cross-language
census_relevance: high
verification:
  machine_extracted: 48
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Albadi, Kurdi, and Mishra (2022) — Religiously Intolerant Arabic Videos

## Full Citation

Albadi, Nuha, Maram Kurdi, and Shivakant Mishra. 2022. “Deradicalizing YouTube: Characterization, Detection, and Personalization of Religiously Intolerant Arabic Videos.” *Proceedings of the ACM on Human-Computer Interaction* 6(CSCW2), Article 505. https://doi.org/10.1145/3555618.

## Publication Status

The PDF is an author-version manuscript carrying an arXiv stamp, but its first page identifies the definitive peer-reviewed publication as the November 2022 PACMHCI CSCW2 article, DOI `10.1145/3555618`; it should not be cataloged as merely an arXiv preprint (p. 1). [🤖]

## One-Sentence Contribution

The paper combines a September 2019 Arabic religious-keyword sample, crowdsourced annotations, a multimodal hate classifier, a five-level nonpersonalized recommendation crawl, and eight trained Google profiles to show substantial religious-intolerance exposure within this bounded frame while leaving platform-wide Arabic prevalence and realized radicalization unmeasured (pp. 2–3, 5–8, 14–20). [🤖]

## Research Question

The study asks how much religiously intolerant content appears in its Arabic religious search and recommendation samples, which religious groups are targeted, whether recommendations connect non-hateful and hateful videos, and whether profile ideology, denomination, and gender change audit outputs (pp. 2–3). [🤖]

## Discovery and Sample Funnel

- **Collection date and interface:** The nonpersonalized corpus was collected through YouTube Data API v3 in September 2019; the authors treat API responses as approximating a logged-out rather than personalized user state (p. 5). [🤖]
- **Queries:** The team manually compiled 208 neutral Arabic keywords referring to Muslims, Christians, Jews, atheists, Sunni, and Shia, including grammatical-number, gender, and spelling variants while excluding slurs and insults (p. 6). [🤖]
- **Retrieval rule:** For each keyword, the API returned up to 50 videos sorted by relevance; the team retained metadata, thumbnails, and up to 100 recent comments per video (p. 6). [🤖]
- **Search-result pool:** The resulting pool contained 5,192 unique videos: 1,172 Christian-query videos, 1,003 Muslim-query videos, 850 Shia-query videos, 782 Jewish-query videos, 739 Sunni-query videos, and 646 atheist-query videos (p. 6, Table 1). [🤖]
- **Annotation sample:** The authors randomly selected 500 videos from each of the six query-group pools, producing an intentionally balanced 3,000-video ground-truth sample rather than preserving the groups’ natural retrieved proportions (p. 6). [🤖]
- **Annotation outcome:** Within the 3,000-video sample, 29.53% were labeled hateful, 52.97% non-hateful, and 17.50% unrelated; unrelated included deleted videos, semantically irrelevant results, and non-Arabic videos without Arabic subtitles (pp. 7–8). [🤖]
- **Classifier sample:** Excluding 525 unrelated videos left 2,475 hateful or non-hateful videos, split 70%/10%/20% for training, validation, and held-out testing (p. 10). [🤖]
- **Recommendation cascade:** Starting from the 3,000 annotated seeds, the API collected up to four recommendations per video for five levels, yielding 8,069, 23,319, 60,466, 137,789, and 286,190 unique videos at levels 1–5, respectively (pp. 6, 14, Tables 2 and 5). [🤖]
- **Cross-level denominator:** Deduplicating across all five levels produced 351,262 unique recommended videos and tracing repeated recommendation instances produced 929,596 directed edges (pp. 6, 14–15). [🤖]
- **Internal count discrepancy:** Table 2 reports 60,466 unique level-3 videos, while the hateful and non-hateful counts in Table 5 sum to 60,646; the article does not reconcile the 180-video difference (pp. 6, 14). [🤖]

## Language and Geographic Scope

Arabic keywords define the discovery frame, and crowdworkers explicitly placed non-Arabic sampled videos without Arabic subtitles in the unrelated category; this direct language check applies to the 3,000 annotated videos, not to every video in the 351,262-video cascade (pp. 6–8). [🤖]

The paper does not establish channel country, uploader country, viewer country, or a representative Arab-region population. Annotators were located in Arab countries, primarily Egypt and Algeria, while the personalized audit’s controlled geographic location is not reported (pp. 7, 16). [🤖]

## Annotation and Construct Definition

Three Arabic-speaking Appen workers judged each sampled video as hateful, non-hateful, or unrelated; 151 workers participated, the first-question agreement score averaged 0.84, and target-group agreement averaged 0.46 (pp. 7–8). [🤖]

The operational construct is religious intolerance: content intended to insult, offend, hurt, or incite hate, discrimination, or violence based on religion or its absence. It is not a complete measure of Islamist extremism, terrorism, jihadist propaganda, political radicalization, or all hate speech (pp. 2, 7). [🤖]

## Classifier and Validation

The selected model combines title and description embeddings with video/channel statistics and comment classifications; on the held-out portion of the 2,475-video labeled set it achieved precision 0.67, recall 0.71, F1 0.69, accuracy 0.76, and AUROC 0.79 (pp. 11–13, Table 3). [🤖]

The recommendation-domain validation used only 100 manually reviewed videos—20 per depth—with eight hateful examples total; it yielded precision 0.60, recall 0.75, F1 0.67, and accuracy 0.94, while level 5 contained no true hateful example (pp. 13–14, Table 4). [🤖]

The article does not propagate classifier uncertainty into confidence intervals for corpus prevalence or transition estimates, so its predicted percentages should be read as point estimates conditional on the model (pp. 13–15). [🤖]

Because the binary classifier excludes the training sample’s unrelated class, applying it to the full recommendation cascade forces religiously unrelated or non-Arabic drift into hateful/non-hateful predictions; the authors themselves observed more religiously unrelated videos at deeper levels (pp. 10, 14). [🤖]

## Main Findings and Exact Denominators

1. **Search annotation:** 29.53% of the balanced 3,000-video six-group sample was labeled hateful. This is not 29.53% of the original 5,192 retrieved videos, all Arabic searches, or Arabic YouTube (pp. 6, 8). [🤖]
2. **Targets within hateful annotations:** Shia were targeted in about 34% and atheists in about 33% of hateful videos; targets could be multiple, so shares exceed 100% (p. 8). [🤖]
3. **Within-group annotation:** 55% of the 500-video atheist set and 46% of the 500-video Shia set were labeled hateful toward the focal group (p. 8). [🤖]
4. **Unique first-level videos:** The classifier labeled 1,678 of 8,069 unique first-level recommendations hateful, or 20.80% (p. 14, Table 5). [🤖]
5. **Unique cross-level videos:** After cross-level deduplication, 42,710 of 351,262 recommended videos were labeled hateful, or 12.15%; the percentage declines by depth as the cascade drifts away from religious discussion (p. 14, Table 5). [🤖]
6. **Recommendation edges:** Of 929,596 captured transitions, 94,567 were non-hateful-to-hateful and 42,790 hateful-to-hateful, so 137,357 edges—about 14.78%—pointed to predicted-hateful videos (p. 15, Table 6). [🤖]
7. **Conditional edge risk:** Predicted-hateful destinations made up about 12% of edges from non-hateful sources and about 31% of edges from hateful sources (p. 15). [🤖]
8. These graph outputs measure recommendation opportunities under a top-four, five-level API crawl, not clicks, watch time, belief change, or individual radicalization (pp. 15, 19). [🤖]

## Personalized Audit Funnel

The authors created eight accounts crossing assigned ideology (radical/moderate), denomination (Sunni/Shia), and profile gender (male/female), with age fixed at 26; these attributes were researcher-set, not inferred from observed users (p. 15). [🤖]

Cleric lists were seeded through interviews with five Shia and six Sunni members of the authors’ personal networks, retained when mentioned at least twice, and checked by the authors; the final lists contained 10 radical and 9 moderate Sunni clerics and 2 radical and 5 moderate Shia clerics (pp. 15–16). [🤖]

Profiles accumulated 4.5 hours of manually created watch history over nine weeks. Sessions were controlled for location, device specifications, Wi-Fi, browser mode, timing, and broad selection rules, but male profiles were operated by the first author and female profiles by the second, and paired profiles could not always watch the same videos (p. 16). [🤖]

The search audit queried five Arabic group names—Shia, Sunni, Jews, Christians, and atheists—and captured the top 10 results for each of eight profiles, yielding 400 video IDs (pp. 16–17). [🤖]

The recommendation audit collected the top 10 recommendations for each profile’s 50 search results, producing 500 recommendation IDs per profile and 4,000 recommendation instances overall (p. 17). [🤖]

## Personalized Audit Findings

1. High-level comparisons found no significant overall radical-versus-moderate effect, Sunni-versus-Shia effect, or male-versus-female effect on search or recommendation outputs after false-discovery-rate adjustment (pp. 17–18). [🤖]
2. Within Shia profiles, radical profiles received 339 predicted-hateful recommendations per 1,000 compared with 263 for moderate profiles (`RR = 1.29`, adjusted `p < .01`) (pp. 17–18, Table 7). [🤖]
3. Within moderate profiles, Sunni profiles received 318 predicted-hateful recommendations per 1,000 compared with 263 for Shia profiles (`RR = 1.21`, adjusted `p < .05`) (pp. 17–18, Table 7). [🤖]
4. Within Sunni profiles, male profiles received 331 predicted-hateful recommendations per 1,000 compared with 285 for female profiles (`RR = 1.16`, adjusted `p < .05`) (pp. 17–18, Table 7). [🤖]
5. Personalized recommendation instances were classified hateful at 30.45% (1,218/4,000), versus 20.80% (1,678/8,069) among unique first-level API recommendations, reported as `RR = 1.46`; personalized and API search results did not differ significantly (pp. 17–18, Table 7). [🤖]
6. That personalization contrast also changes query sets, seed composition, capture interface, observation unit, and potentially collection time; it therefore does not isolate personalization as cleanly as a simultaneous matched-account comparison would (pp. 5–6, 16–18). [🤖]
7. The gender contrast is additionally entangled with operator identity and nonidentical watched videos, so the subgroup difference should be treated as an audit-profile association rather than a demographic causal effect (pp. 16–18). [🤖]

## Availability Recheck

In September 2021, two years after initial collection, 16.44% of classifier-labeled hateful videos and 13.14% of non-hateful videos were unavailable; 83.56% of predicted-hateful videos remained available (p. 20). [🤖]

Unavailable status does not identify whether YouTube moderation, uploader deletion, privacy changes, copyright enforcement, or another process caused removal, so the recheck cannot by itself estimate moderation efficacy (p. 20). [🤖]

## Limitations / Scope Conditions

The authors explicitly state that their nonpersonalized sample may not represent all Arabic religious videos because the population size is unknown (p. 20). [🤖]

They also limit the personalized audit to eight deliberately polarized profiles consuming only religious content and recommend broader user types and behaviors in future audits (p. 20). [🤖]

The discovery design is bounded twice: relevance-ranked, top-50 results for 208 researcher-selected keywords determine the 5,192-video pool, and equal 500-video sampling by religious group determines the 29.53% annotation denominator (pp. 5–8). [🤖]

Religious intolerance and recommendation exposure are not equivalent to radicalization. The authors acknowledge that radicalization may occur offline or elsewhere and that users choose among recommendations rather than blindly following all four captured options (p. 19). [🤖]

## Temporal Scope

The core nonpersonalized crawl represents September 2019, during the platform’s recommendation-policy transition; the availability check extends only to September 2021. The paper was published in November 2022 but does not provide post-2021 recommendation evidence (pp. 5, 20–21). [🤖]

## Key Quotes

No direct quotations are extracted for this machine-draft card.

## Relation to This Project

- **Methods companion:** High-value example of why discovery, annotation, classifier, unique-video, edge, and audit-instance denominators must be reported separately. [PROJECT]
- **Paper 1 (attention economy):** The study measures potential recommendation exposure, not Arabic view share or realized attention. [PROJECT]
- **Paper 2 (mobility):** Recommendation edges are possible pathways but do not track user movement. [PROJECT]
- **Later studies:** `study5-cross-language` gains a substantive Arabic audit case, while `study3-media-system` gains evidence that 2019 recommendation outputs differed by topic and trained profile within a narrow religious-content subsystem. [PROJECT]

## Linked Claims

- `claim_recommendation_radicalization_methodological_heterogeneity`
- `claim_recommendation_radicalization_audits_need_user_preference_models`

## Cross-References

- **Themes:** [[recommendation_radicalization]], [[cross_linguistic_variation]], [[descriptive_deficit]]
- **Methods:** [[recommendation_audit]]
- **Debates:** [[rabbit_hole_debate]], [[pre_2019_vs_post_2019_algorithm]]
- **Related sources:** [[hussein_et_al_2020]], [[ribeiro_et_al_2020]], [[faddoul_et_al_2020]], [[ribeiro_veselovsky_west_2023]]
