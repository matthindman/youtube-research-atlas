---
type: method-page
canonical_name: channel_classification
title: "Channel Classification"
status: machine-draft
method_family: classification
themes_touched:
  - descriptive-deficit
  - governance-data-access
project_modules:
  - classification-llm
  - discovery-completeness
  - api-compliance
  - public-affairs
last_refreshed: 2026-07-15
verification:
  machine_extracted: 31
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
---

# Channel Classification

## What This Method Is

[LIT] Channel-classification methods try to discover and sort large
sets of YouTube channels into meaningful categories. Some variants
scale beyond exhaustive review, while others use intensive manual
screening to define a bounded subsystem. In the current atlas, the method
appears in five linked forms: Simonet's historical internal
video-to-entity-to-taxonomy pipeline, Rieder's large-scale crawl of
channel relations and metadata, Boesinger et al.'s embedding-based
reconstruction of channel similarity from public traces, and Zaitsev
and Clark's commenter-subscription discovery plus KNN classification
pipeline, alongside Felitti's manually screened Brazilian far-right
channel frame (Simonet 2013, pp. 1295-1296; Rieder et al. 2020, § 2.1;
Boesinger et al. 2024, pp. 2084-2087; Zaitsev and Clark 2025, § III;
Appendix B-C; Felitti 2022, p. 10; p. 30 nn. 1-2). [🤖]

## Where It Has Been Used

[LIT] The five sources in this branch cover distinct access regimes and
classification logics. Simonet shows how YouTube itself operationalized
taxonomy-based channel discovery in 2013; Rieder shows what late-2019
crawling could still do when public subscriptions, featured channels,
and high API quotas were available; Boesinger shows how to replace
exhaustive manual channel discovery with embeddings from public
relational traces; and Zaitsev and Clark show how co-subscription
embeddings can support both channel discovery and supervised political
classification when a labeled seed set is available. Felitti instead
shows a high-interpretability but low-auditability manual subsystem
design: channels are judged Bolsonaro-aligned and retained if they have
more than 50,000 subscribers and/or belong to a federal-government
member (Felitti 2022, p. 10; p. 30 nn. 1-2). [🤖]

[LIT] These designs answer different questions. Felitti's frame is
suited to studying narratives within a visible political ecosystem, but
not to estimating political-channel prevalence, missing-channel recall,
or Portuguese-language platform shares. The scalable variants target
larger discovery universes but introduce their own trace and access
dependencies (Simonet 2013, pp.
1295-1302; Rieder et al. 2020, § 2.1-§ 2.3; Boesinger et al. 2024, pp.
2084-2087; Zaitsev and Clark 2025, § III-§ VI; Felitti 2022, pp. 10-11,
30). [🤖]

| Source | Data | Sample | Key Design Choice | Verified |
|--------|------|--------|-------------------|----------|
| simonet_2013 | Video/channel metadata, Freebase entities and properties, search logs, co-watch sessions, and uploader history | Whole YouTube corpus of the period, deployed in 8 languages | Starts from a platform-internal semantic-entity layer and uses a three-step pipeline tuned for discovery-product precision and coverage | [🤖] |
| rieder_2020 | `channels` / `playlistItems` / `videos` endpoints plus public featured-channel and subscription links | 36.3M channels discovered; 4.4M above 1k subscribers | Uses a breadth-first crawl organized around YouTube's creator tiers and treats platform-native categories as an object of analysis rather than as ground truth | [🤖] |
| boesinger_et_al_2024 | Reddit YouTube links, Data API metadata, recent-video text, and InnerTube recommendations | 7.5M raw channels shared on Reddit; 44k released large English-language channels | Compares social-sharing, content, and recommendation embeddings instead of assuming one public trace is sufficient | [🤖] |
| zaitsev_clark_2025 | Public commenter subscriptions, Data API video/comment queries, labeled political-channel sets, and Social Blade traffic | 12.6M discovered channels; 7,224 final socio-political channels | Treats subscriptions as sentences for `chan2vec`, then separates high-recall discovery from high-precision final classification | [🤖] |
| felitti_2022 | Manual channel review, API video metadata, YouTube automatic transcripts, keyword categories, and news stories | 307 Brazilian far-right channels; >341k initial videos and 299,470 transcript-available videos | Defines relevance as >50k subscribers and/or federal-government membership, then manually requires Bolsonaro-aligned content | [🤖] |

## Strengths and Assumptions

[LIT] The main strength of channel classification is scale. The public
research variants in the current atlas show that observable traces can
map channel ecosystems far beyond the small head-channel or
keyword-search corpora that dominate a great deal of YouTube work
(Rieder et al. 2020, § 2.1-§ 2.2; Zaitsev and Clark 2025, § VI). [🤖]

[LIT] Manual channel classification offers a different strength:
substantive inspectability. Felitti states the ideological cues and
relevance threshold directly, making it possible to understand why a
channel belongs in the analytic subsystem even though the study cannot
quantify recall outside that subsystem (Felitti 2022, p. 10; p. 30 nn.
1-2). [🤖]

[LIT] A second strength is that relational traces often recover more
than one dimension at once. Co-subscription links, Reddit sharing, and
recommendation graphs can encode semantic similarity, ideological
orientation, and audience overlap even when researchers do not manually
annotate every channel beforehand (Boesinger et al. 2024, pp.
2085-2087; Zaitsev and Clark 2025, § III; Appendix B-C). [🤖]

[LIT] The method assumes that the public traces researchers can observe
are informative about channel similarity and that the missing parts of
the platform do not systematically overturn the inferred structure. That
assumption is plausible in these papers, but each one also shows how
trace choice becomes a coverage choice (Rieder et al. 2020, § 2.2;
Boesinger et al. 2024, p. 2087; Zaitsev and Clark 2025, § VII). [🤖]

## Known Weaknesses

[LIT] Channel-classification methods are highly access-regime dependent.
Rieder and Zaitsev both rely on public subscription visibility or very
generous API affordances that later became harder to reproduce, so the
method family cannot be described apart from the period-specific
infrastructure that made it possible (Rieder et al. 2020, § 2.1; note
12; Zaitsev and Clark 2025, § III.2; § VII). [🤖]

[LIT] The oldest source also shows a different kind of opacity:
Simonet's internal pipeline documents what YouTube itself could do with
platform-internal data and product signals, but outsiders cannot
replicate that exact stack, so historical platform-side classification
should not be confused with public research affordances (Simonet 2013,
pp. 1296-1302). [🤖]

[LIT] The observed public trace also shapes who gets represented.
Boesinger's embeddings are strongest for large English-language channels
shared on Reddit, while Zaitsev and Clark's political map depends on
English-language socio-political seeds and minimum subscription
thresholds; neither should be mistaken for a full-platform multilingual
census (Boesinger et al. 2024, pp. 2085-2087; Zaitsev and Clark 2025,
Appendix D; § VII). [🤖]

[LIT] Channel-level classification is also coarse when creators post
heterogeneous content. The method can map ecosystems and channel
universes well while still missing within-channel variation that later
video-level estimators or manual coding may need to recover (Zaitsev and
Clark 2025, § VII; Rieder et al. 2020, § 4). [🤖]

[LIT] Manual political frames add a candidate-universe problem. Felitti
reports who qualifies once considered, but not how the full pool of
candidate Brazilian channels was discovered, how many were rejected, or
whether a second coder agreed. The result is a transparent rule applied
to an unmeasured discovery frame (Felitti 2022, p. 10; p. 30 nn. 1-2).
[🤖]

[LIT] Downstream filters can also silently redefine a classified
channel corpus. In Felitti, more than 341,000 extracted videos become
299,470 analyzed videos because automatic transcripts are unavailable
for the remainder; without missingness diagnostics, the transcript
corpus is not demonstrably representative even of the selected 307
channels' uploads (Felitti 2022, p. 10). [🤖]

## Variants in the Literature

[LIT] The current atlas now contains five direct variants. Simonet is a
historical internal product-classification design; Rieder is a public
crawl-and-description design that treats discovery itself as a major
methodological contribution; Boesinger is an embedding-construction
design that asks which public trace best captures channel similarity;
Zaitsev and Clark is a discovery-plus-classification design that
turns embeddings into a supervised mapping pipeline for a specific
political universe; and Felitti is a purposive manual-screening design
for a visible national political subsystem (Simonet 2013, pp. 1295-1302; Rieder et al. 2020, §
2.1-§ 2.3; Boesinger et al. 2024, pp. 2085-2087; Zaitsev and Clark
2025, § III-§ VI; Felitti 2022, p. 10; p. 30). [🤖]

[LIT] Another key variant is the representation layer. Some approaches
begin from platform metadata and network links; some from off-platform
sharing; some from recommendations; and some from co-subscription
behavior. These are not interchangeable, because each privileges a
different part of YouTube's public surface (Boesinger et al. 2024, pp.
2085-2087; Zaitsev and Clark 2025, Appendix B-D). [🤖]

[LIT] Evaluation also varies. The current source set combines coverage
estimation, classifier accuracy, human semantic judgments, partisan-rank
correlations, and comparison against external benchmarks. That diversity
is useful because no single benchmark can establish both label accuracy
and ecosystem coverage at once (Boesinger et al. 2024, pp. 2085-2087;
Zaitsev and Clark 2025, § VI; Appendix C-E). [🤖]

## What the Census Project Does Differently

[PROJECT] The Census project should treat channel classification as a
stack rather than as a single model choice: discovery universe,
available traces, representation, classifier, and coverage diagnostics
all need to be documented separately. [🤖]

[PROJECT] The project can borrow from embeddings and co-subscription
logic, but it should be explicit that current access conditions are not
the same as the 2019-2020 environment documented by Rieder and Zaitsev.
Any modern pipeline will need substitute public traces and direct
calibration against missing-channel risk. [🤖]

[PROJECT] When ideology is only one axis of classification, this method
should be paired with [[ideology_estimation]] rather than collapsed into
a single left-right map. The project's public-affairs taxonomy is wider
than partisan placement alone. [🤖]

[PROJECT] For country-language work, the project should never allow a
political-channel inclusion rule to stand in for a language classifier.
Felitti's Brazil/Bolsonarism/relevance/transcript stack is analytically
valuable precisely because each filter can be named; the Census should
report the coverage loss and target estimand after every corresponding
filter (Felitti 2022, pp. 10, 30). [🤖]

## Open Methodological Questions

- What current public traces can replace public commenter
  subscriptions without collapsing recall for small or politically
  marginal channels? [🤖]
- How should the project relate platform-internal taxonomies optimized
  for discovery products to external research taxonomies optimized for
  transparency and reproducibility? [🤖]
- How should the project benchmark English-linked or Reddit-linked
  classification infrastructure against multilingual and channel-tail
  coverage needs? [🤖]
- What is the right evaluation design when no platform-wide ground
  truth exists: label accuracy, coverage estimates, or downstream task
  performance? [🤖]
- How should manual political-channel screens report candidate discovery,
  exclusion counts, intercoder reliability, and borderline cases so that
  both precision and recall risks are auditable? [🤖]
- When captions or transcripts are required downstream, which channel and
  video characteristics predict missingness, and how much do the resulting
  exclusions change content and view-weighted estimates? [🤖]

## Cross-References

- **Themes:** [[descriptive_deficit]], [[governance_data_access]]
- **Related methods:** [[ideology_estimation]]
- **Papers that use this method:** [[simonet_2013]], [[rieder_2020]], [[boesinger_et_al_2024]], [[zaitsev_clark_2025]], [[felitti_2022]]
