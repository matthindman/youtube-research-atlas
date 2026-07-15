---
source_id: kaiser_et_al_2021
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Fighting Zika With Honey: An Analysis of YouTube’s Video Recommendations on Brazilian YouTube"
authors:
  - "Kaiser, Jonas"
  - "Rauchfleisch, Adrian"
  - "Córdova, Yasodara"
year: 2021
venue: "International Journal of Communication 15: 1244-1262"
doi: null
temporal_scope: "Crawl date not reported; manuscript submitted June 15, 2020 and published in 2021"
themes:
  - recommendation-radicalization
  - cross-linguistic-variation
  - descriptive-deficit
project_modules:
  - public-affairs
  - discovery-completeness
census_papers:
  - methods-companion
  - paper1-attention-economy
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 42
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Kaiser, Rauchfleisch, and Córdova (2021) — Zika Recommendations on Brazilian YouTube

## Full Citation

Kaiser, Jonas, Adrian Rauchfleisch, and Yasodara Córdova. 2021.
“Fighting Zika With Honey: An Analysis of YouTube’s Video
Recommendations on Brazilian YouTube.” *International Journal of
Communication* 15: 1244-1262.

## One-Sentence Contribution

The study maps a two-round, nonpersonalized recommendation network
starting from 450 Brazilian-locale search results for the single query
`Zika`, finding Portuguese- and English-associated clusters plus
misinforming examples embedded near legitimate health content, while
not measuring realized exposure or misinformation prevalence across
the network (pp. 1249-1258). [🤖]

## Why This Source Matters

This is a valuable non-U.S., partly Portuguese-language example of a
platform-level recommendation audit. It configures a headless browser
on a Brazilian server with Portuguese interface language and Brazil as
the location rather than treating the default U.S./English interface
as universal (p. 1249). [🤖]

It also exposes a common inferential gap. A recommendation graph shows
which videos were connected by the captured interface under specified
conditions; it does not show which recommendations users saw, clicked,
watched, believed, or shared (pp. 1249, 1257-1258). [🤖]

The article's strongest misinformation language outruns its validation
design. The authors inspect examples and the 20 most-recommended videos
but do not manually classify all 20,509 network videos, and they state
that they cannot quantify how much misinformation entered at each
recommendation level (pp. 1252, 1257). [🤖]

## Research Questions

The study asks which video communities YouTube's recommendation system
forms around Zika, which topic communities appear, and how topic flows
differ across search and two recommendation rounds (pp. 1248-1249).
[🤖]

## Query, Locale, and Seed Frame

The only reported search query is the exact single term `Zika`. The
authors collected the top 450 results returned by that query; no
additional Portuguese synonyms, misspellings, disease terms, or
misinformation-specific queries seeded the crawl (p. 1249). [🤖]

The search ran from a Brazilian server in a nonpersonalized headless
browser with the interface language set to Portuguese and location set
to Brazil. The authors frame this as Brazilian YouTube, but it is an
interface-and-server operationalization rather than a sample of
Brazilian users or Brazil-based channels (p. 1249). [🤖]

The article does not report the crawl date. It reports only a manuscript
submission date of June 15, 2020, so the recommendation graph cannot be
placed more precisely within YouTube's changing policy and ranking
regime (pp. 1244, 1258). [🤖]

## Crawl Depth and Recommendation Capture

For each of the 450 search-result seeds, the authors collected the top
10 sidebar recommendations through YouTube's API. They then repeated
the same collection once for videos added in the first round, yielding
two recommendation expansions beyond search (p. 1249). [🤖]

The choice of ten recommendations was intended to approximate what an
anonymous user might plausibly encounter without scrolling to the
bottom of the page. It is a researcher-set rank cutoff, not a claim
that recommendations below rank ten have zero exposure (p. 1249).
[🤖]

The authors tested public/incognito browser states, VPN conditions, and
an API in efforts to avoid personalization, but the paper does not
present a formal stability analysis across repeated collection times,
sessions, devices, or API/browser surfaces (pp. 1249, 1257-1258). [🤖]

The resulting data represent generalized anonymous or platform-level
recommendations under the study's configured conditions. Logged-in
personalization, subscriptions, watch histories, and individual choice
are outside the design (pp. 1245, 1249, 1258). [🤖]

## Network Denominators

The full video recommendation graph contains 20,509 unique video nodes
and 30,583 directed recommendation edges. Nodes are videos discovered
from the 450 seeds or two expansion rounds; edges indicate captured
recommendation relations (p. 1252). [🤖]

The full channel graph aggregates those videos to 10,003 channel nodes
and 19,522 channel-to-channel edges. Multiple video recommendations
between the same pair of channels become an edge with weight greater
than one (pp. 1249-1250). [🤖]

The two graphs therefore have different edge denominators: 30,583
distinct directed video relations versus 19,522 aggregated channel
relations, with additional multiplicity stored in channel-edge weights
(pp. 1249-1252). [🤖]

The authors apply Louvain community detection to directed video and
channel graphs and report modularity of .91 for the video graph and .82
for the channel graph (pp. 1250-1251). [🤖]

The displayed core video network is a filtered subset of 988 nodes and
2,888 edges, retaining videos with indegree of at least two—that is,
videos recommended at least twice inside the captured graph (p. 1253).
[🤖]

Indegree and network prominence are not view counts. A video can have
few incoming edges in this crawl while having substantial platform
views, or many captured recommendation edges without receiving a
proportional share of user attention (pp. 1250, 1252-1253, 1257). [🤖]

## Topic Model and Validation

The structural topic model uses titles, descriptions, and tags for
20,499 documents. This is ten fewer than the video graph because ten of
the 20,509 videos lacked enough textual information (pp. 1250-1251).
[🤖]

The preprocessing uses Portuguese and English stop-word lists, removes
punctuation and numbers, stems English, Spanish, and Portuguese terms,
and retains words appearing at least ten times in the corpus (p. 1250).
[🤖]

The authors compare models ranging from 10 to 200 topics and select
200 after inspecting high-probability and FREX terms; they then manually
select 12 topics deemed most relevant to the Zika case (pp. 1250-1251,
1254). [🤖]

Only 11.06% of nodes in the core topic-network visualization receive
one of those 12 selected topic colors; 88.94% are gray because none of
the selected topics is assigned. The figure is therefore not a full
semantic classification of the network (p. 1255). [🤖]

Among directed recommendation edges, 46.8% share at least one creator-
supplied tag, 31.8% share at least two, 23.0% at least three, 12.4% at
least five, and 5.9% at least ten. The denominator is recommendation
edges, not videos or viewers (pp. 1250-1251). [🤖]

Manual misinformation checking is limited. The authors report that
only one of the 20 most-recommended videos was noted as containing
falsehoods and discuss several additional examples, but they do not
report a codebook, multiple coders, intercoder reliability, or a
network-wide validation sample (p. 1252). [🤖]

## Language Classification and Comparison

The paper identifies Portuguese/Brazilian and English-language
communities through inspection of network and topic structure, but it
does not report an automated language classifier, coding protocol,
accuracy estimate, or intercoder reliability for video language (pp.
1252-1255, 1257-1258). [🤖]

In the search ranks, three of the top 20 and 25 of the top 100 videos
were English-language. From ranks 101-450, English videos were described
as slightly more prominent than Portuguese videos, but exact counts for
that interval are not reported (pp. 1257-1258). [🤖]

The core network contained several English-language communities but
only two core Brazilian communities: one centered on Zika and another
on mosquito-transmitted diseases such as dengue and chikungunya (pp.
1253-1255). [🤖]

The authors note that the English side appeared more fragmented and
consider both topic-model language performance and Brazilian-server
ranking effects as explanations. The design does not isolate language
from geography, ranking position, corpus size, or topic-model quality
(pp. 1255, 1257-1258). [🤖]

The search term is also lexically ambiguous across cultures: it
retrieved videos involving musician MC Zika, Slovakian creator Lady
Zika, and the Yugoslav television title *Žikina dinastija*. These
off-topic paths are part of the observed recommendation network rather
than random noise from a platform-wide Portuguese sample (pp.
1252-1253). [🤖]

## Main Findings

The most prominent Brazilian and English-associated Zika communities
mostly contained legitimate health information, and no Louvain
community centered cleanly on misinformation or conspiracy theories
(pp. 1252-1255). [🤖]

Examples promoting honey or garlic remedies and antivaccination claims
appeared inside or adjacent to communities containing legitimate
health information, including in the second recommendation round (pp.
1253, 1256-1257). [🤖]

Across the three captured stages, Zika's relative topical prominence
declined while dengue/chikungunya, HIV, remedies, and baby/pregnancy
topics gained prominence. The Sankey diagram describes flows among
captured recommendation stages, not user clicks through a three-step
trajectory (pp. 1255-1257). [🤖]

Music communities had the highest views in the observed network,
averaging more than one million views per video, partly because the
ambiguous query reached entertainment content. Named misinformation
examples had much lower view counts, but the paper does not report a
network-wide misinformation view share (p. 1257). [🤖]

## What the “Long Tail” Means Here

The article uses the recommendation long tail for channels or videos
that are present in the crawl but receive fewer incoming recommendation
links than the network's most-recommended head. It is a rank position
within this query-conditioned graph, not the tail of all YouTube
channels, videos, views, or watch time (pp. 1252, 1257-1258). [🤖]

Because misinformation was not coded across the full head and tail,
the paper does not estimate a tail prevalence rate or compare a defined
misinformation numerator against head and tail denominators. Its claim
that misinformation is more prevalent in the long tail is a pattern
in manually inspected examples and network placement, not a quantified
prevalence estimate (pp. 1252, 1255, 1257). [🤖]

The phrase also does not mean that users traveled into the tail. The
study captures available recommendation edges under anonymous settings
without observation of impressions, scrolling, clicks, autoplay,
retention, or watch histories (pp. 1249, 1257-1258). [🤖]

## Interpretation Boundaries

The network supports a claim about recommendation adjacency: some
misinforming examples were connected to legitimate Zika information
under an undated Brazilian-locale audit. It does not establish how
often such edges were served to users or how often users followed them
(pp. 1249, 1253-1258). [🤖]

The absence of a separate misinformation community does not show that
the algorithm cannot distinguish truth from falsehood; community
detection optimizes network modularity, not factual accuracy, and the
study does not directly test YouTube's internal classification system
(pp. 1250, 1253-1255). [🤖]

The study is a Zika-query case, not a representative sample of
Portuguese YouTube, Brazilian YouTube, health videos, or recommendation
traffic. Its topology is conditioned on one ambiguous seed query, one
locale configuration, ten visible recommendations, and two expansions
(pp. 1249, 1257-1258). [🤖]

## Implications for the Census Project

The Census project can test whether Portuguese-language health and
misinformation channels occupy different platform-wide view-share and
channel-share positions, but those estimands should not be treated as
replications of this query-conditioned recommendation graph. [🤖]

Any comparison should separately report video nodes, channels,
recommendation edges, impressions where available, views, and watch
time. Kaiser et al. show why collapsing network indegree into attention
would obscure the quantity actually measured. [🤖]

Cross-language work should use explicit language classification and
validation while controlling for query meaning and locale. The paper's
Portuguese/English contrast is a useful hypothesis generator, not a
platform-wide language benchmark. [🤖]

## Cross-References

- **Themes:** [[recommendation_radicalization]], [[cross_linguistic_variation]], [[descriptive_deficit]]
- **Methods:** [[recommendation_audit]]
- **Claims:** `claim_recommendation_graphs_measure_opportunity_not_realized_attention`
- **Papers:** [[methods_companion_dossier]], [[paper1_attention_economy_dossier]]
