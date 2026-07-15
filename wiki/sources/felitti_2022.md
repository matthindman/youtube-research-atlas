---
source_id: felitti_2022
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Turvando as águas: três casos de coordenação de discurso político da extrema-direita no YouTube Brasil"
authors:
  - "Felitti, Guilherme"
year: 2022
venue: "Internet & Sociedade 3(1)"
doi: null
temporal_scope: "Videos published January 1, 2018-September 30, 2021; article published August 2022"
themes:
  - news-ecosystem
  - cross-linguistic-variation
project_modules:
  - public-affairs
  - taxonomy
census_papers:
  - study3-media-system
  - study5-cross-language
  - study9-inauthentic-networks
census_relevance: medium
verification:
  machine_extracted: 68
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Felitti (2022) — Far-right political-discourse coordination on YouTube Brazil

## Full Citation

Felitti, Guilherme. 2022. "Turvando as águas: três casos de
coordenação de discurso político da extrema-direita no YouTube Brasil."
*Internet & Sociedade* 3 (1): 5-30.
https://revista.internetlab.org.br/turvando-as-aguas-tres-casos-de-coordenacao-de-discurso-politico-da-extrema-direita-no-youtube-brasil/

## One-Sentence Contribution

Using automatic transcripts from 299,470 videos posted by a manually
selected set of 307 Brazilian Bolsonaro-aligned channels, Felitti traces
three political cases and argues that recurring bursts of similar
framing are consistent with two response patterns: rapid reuse of an
already available narrative and iterative testing of narratives until a
common line emerges (pp. 10-11, 26-27). [🤖]

## Research Question

How do Brazilian far-right YouTube channels coordinate discourse around
political events, which channels appear to propel the response waves,
and how do those waves compare with the timing of coverage in a major
Brazilian newspaper? (pp. 8-10) [🤖]

## Data, Sample, Geography, and Period

- **Channel universe:** The author manually reviewed candidate channels
  and retained those whose content aligned with Bolsonarism—for example,
  videos praising Jair Bolsonaro, his government, or his allies
  (p. 10). [🤖]
- **Relevance threshold:** A channel qualified as relevant if it had
  more than 50,000 subscribers and/or belonged to a member of Brazil's
  federal government (p. 30 n. 2). [🤖]
- **Channel count:** The resulting political-channel corpus contained
  307 channels characterized by the author as the most relevant
  far-right channels in Brazilian political debate (pp. 6, 10). [🤖]
- **Initial video stock:** Official YouTube API extraction returned a
  little more than 341,000 videos from the selected channels (p. 10).
  [🤖]
- **Analytic video stock:** The transcript-conditioned corpus contained
  299,470 videos after videos without YouTube automatic transcripts were
  excluded (pp. 6, 10). [🤖]
- **Transcript retention:** Taking 341,000 as the approximate initial
  denominator, the final corpus retained about 87.8% of videos and
  omitted about 12.2%; because the initial count is reported only as
  "slightly more than" 341,000, these percentages are approximate
  rather than exact (p. 10). [🤖]
- **News comparison:** The author scraped 5,838 *Folha de S.Paulo* news
  stories about the three case categories and used those stories as the
  comparison series (pp. 8, 10; p. 30 n. 4). [🤖]
- **Geography:** The sampling frame is Brazilian political channels and
  Brazilian national news, not a random sample of YouTube users, videos,
  channels, or views in Brazil (pp. 8, 10, 30). [🤖]
- **Language:** The analyzed examples and transcripts are Portuguese-
  language Brazilian political content, but the study does not report a
  channel- or video-level language classifier or make Portuguese the
  formal inclusion criterion (pp. 8-11, 30). [🤖]
- **Period:** Videos run from January 1, 2018 through September 30, 2021,
  a window chosen to capture the development of online Bolsonarism from
  the 2018 election cycle through later controversies (p. 10). [🤖]

## Methods

### Channel selection and extraction

The design begins with a purposive political-channel frame. The author
manually evaluated ideology, retaining channels with pro-Bolsonaro
content, and applied the subscriber/government-member rule as the
relevance threshold. The paper does not document the candidate-channel
discovery procedure, candidate count, intercoder reliability, borderline
decisions, or an independent validation set (p. 10; p. 30 nn. 1-2).
[🤖]

Video metadata were extracted through the official YouTube API. The
paper then used `youtube-dl` to save the automatic transcripts generated
by YouTube and a second script to remove repeated transcript passages
(p. 10). [🤖]

Transcript availability is therefore an analytic inclusion rule, not
just a missing covariate. The 41,000-plus omitted videos could differ in
age, length, audio quality, language, channel type, removal status, or
political content, but the paper does not compare retained and omitted
videos on observed characteristics (p. 10). [🤖]

### Case and keyword construction

The author selected three cases: responses to the 2018 murder of
Marielle Franco, references to the 2002 murder of Celso Daniel, and
responses to accusations of *rachadinha* involving Jair Bolsonaro and
his family (pp. 6, 11). [🤖]

The first two cases were selected because analogous dynamics had already
been documented on other platforms; the third was chosen to examine a
challenge to the anticorruption theme central to Bolsonaro's 2018
campaign. The author explicitly says that these cases do not constitute
an exhaustive study of far-right coordination (p. 11). [🤖]

Keyword categories were constructed by manually examining transcripts
of popular videos and adding spelling variants caused by imperfect
automatic transcription (p. 10; p. 30 n. 3). [🤖]

The Marielle category includes variants such as `marielle`, `mariele`,
`mary l`, `marielly`, `mariela`, `mariella`, and `mary`; Celso Daniel is
represented by his name; and the *rachadinha* category combines a broad
set including *rachadinha*, 89,000 variants, cheque variants, Queiroz
variants, Michelle variants, *petrolão*, *mensalão*, *quadrilha*,
*corrupto(s)*, and *corrupção* (p. 10). [🤖]

The press comparison is narrower: it searches *Folha* only for
"Marielle," "Celso Daniel," and "rachadinha" rather than applying the
full YouTube keyword dictionaries to both corpora (p. 10). [🤖]

### Computational and manual analysis

The study uses bag-of-words counts to trace daily frequencies of case
terms and RAKE keyword extraction to identify salient bigrams and terms,
after manually excluding common oral-language expressions (pp. 10-11).
[🤖]

For each case, daily YouTube mentions are plotted against daily *Folha*
mentions. The author then manually investigates prominent waves,
combining publication timing, term mentions, recorded views, video
content, and sequence reconstruction to infer which narratives and
channels appeared early or became prominent (pp. 11-12). [🤖]

The paper notes that YouTube API publication timestamps were three hours
ahead of Brasília time, an important detail for interpreting the
within-day sequencing used in the case narratives (p. 11). [🤖]

The design does not specify a formal statistical test for synchronization,
an expected-rate baseline, a null model for coincident publication, a
network diffusion model, or a preregistered threshold that determines
when similar timing and language count as coordination (pp. 10-11,
26-27). [🤖]

## Main Findings

### Marielle Franco waves

1. In the hours after Marielle Franco's murder, several figures later
   elected to office offered different immediate interpretations. The
   paper reads this variation as a relatively uncoordinated period in
   which actors tested frames that protected Bolsonaro and attacked
   rivals (pp. 12-14, 26). [🤖]
2. In the October 2019 wave following a *Jornal Nacional* report, Jair
   Bolsonaro's own livestream attack on TV Globo supplied a line that
   numerous monitored channels repeated over the following days; the
   paper treats this as a leader-driven response (pp. 15-16). [🤖]
3. In the June 2021 wave surrounding Wilson Witzel's Senate testimony,
   arguments used by Flávio Bolsonaro were repeated by several channels,
   including two *Os Pingos nos Is* videos reported at roughly 607,000
   and 708,000 views (pp. 16-18). [🤖]

### Celso Daniel as a counter-frame

4. Mentions of Celso Daniel in the channel corpus often did not coincide
   with *Folha* coverage and sometimes rose on or shortly after peaks in
   Marielle Franco discussion (pp. 19-20). [🤖]
5. The author interprets the October 2019 sequence—first a Marcos Valério
   allegation about Lula and Celso Daniel, then the Marielle report
   linking a suspect to Bolsonaro's condominium—as evidence that a
   recently rehearsed rival scandal could be redeployed as a defensive
   counter-frame (pp. 19-20). [🤖]

### *Rachadinha* response waves

6. After Fabrício Queiroz's June 2020 arrest, several large channels
   quickly converged on the argument that the arrest was political
   persecution of Bolsonaro; other variants reframed the arrest as proof
   of noninterference or normalized *rachadinha* as widespread practice
   (pp. 21-23, 26). [🤖]
7. Following the July 2021 UOL report alleging *rachadinha* in Jair
   Bolsonaro's former congressional office, the paper finds a slower,
   less consolidated response: persecution claims appeared first, then
   videos accused political rivals of similar practices (pp. 24-25).
   [🤖]
8. The author interprets those rival-directed accusations as a
   "muddying the waters" or mirrored-accusation strategy intended to
   narrow the perceived moral difference between the two sides
   (pp. 24-27). [🤖]

### Cross-case synthesis

9. The conclusion distinguishes a "shelf" pattern, in which a familiar
   response can be published rapidly across channels, from a discovery
   pattern, in which the community tests several narratives before one
   becomes prominent (pp. 26-27). [🤖]
10. Prominent aligned channels, rather than Bolsonaro-family channels,
    often appear to initiate or consolidate these responses, although
    Bolsonaro or close family members sometimes directly set the line
    followed by other channels (pp. 15-18, 27). [🤖]
11. The author suspects that some organization occurs in inaccessible
    messaging groups or closed communities and becomes observable on
    YouTube when multiple channels publish similar arguments. The paper
    does not directly observe those off-platform coordination spaces
    (p. 26). [🤖]

## What the Evidence Does and Does Not Establish

### Strongest supported inference

The study provides unusually broad, longitudinal evidence about how a
preselected Brazilian far-right channel ecosystem discussed three cases.
Its strongest result is descriptive: similar frames recur across
channels in temporally concentrated waves, and some waves follow a
prominent cue from Bolsonaro or a close ally while others show more
initial variation (pp. 12-27). [🤖]

### Coordination inference

Repeated arguments and close publication timing are evidence consistent
with coordination, but they do not uniquely identify coordination. A
shared news event, common ideological incentives, mutual monitoring,
copying after public release, shared audience demand, or use of the same
public source could produce similar patterns without a hidden organizing
channel (pp. 10-11, 26). [🤖]

The paper does not observe communications among channels, establish a
predefined similarity metric, compare the observed bursts with a null
distribution, or estimate whether a suspected leader's publication
caused downstream adoption. Accordingly, its language of indications
and suspicion is more defensible than a causal claim of centrally
directed coordination (pp. 26-27). [🤖]

### Audience and platform effects

The recorded video views help identify prominent examples, but the paper
does not report total views for the corpus, view-weighted prevalence of
frames, unique viewers, watch time, traffic sources, recommendation
exposure, or changes in audience beliefs and behavior (pp. 11-27). [🤖]

Therefore the article cannot establish that the coordinated-looking
content reached a large share of Brazilian YouTube attention, that
recommendations amplified it, that users were persuaded, or that the
identified narratives caused political outcomes. [🤖]

## Limitations / Scope Conditions

- **No platform denominator:** The corpus is a purposive ecosystem of
  ideologically selected channels. It cannot estimate the prevalence of
  far-right channels, videos, views, or viewers on YouTube Brazil
  (pp. 10, 30). [🤖]
- **Head-and-officeholder selection:** The 50,000-subscriber/government-
  member rule favors visible channels and institutionally connected
  political actors. It does not reveal what smaller channels contributed
  or whether the selected 307 capture a known share of relevant views
  (p. 30 n. 2). [🤖]
- **Unspecified discovery frame:** The paper explains how relevance and
  ideology were judged but not how the original candidate set was
  discovered, so recall outside the selected ecosystem cannot be
  assessed (pp. 10, 30). [🤖]
- **Single-coder ideology judgment:** Manual inclusion by the author is
  substantively transparent at the rule level but has no reported
  intercoder reliability, adjudication, or accuracy assessment
  (pp. 10, 30). [🤖]
- **Transcript-conditioned missingness:** More than 41,000 initially
  collected videos lacked usable automatic transcripts. The missing
  share is nontrivial and is not profiled, weighted, or imputed (p. 10).
  [🤖]
- **Transcript error:** The author documents name distortions in
  automatic captions and manually expands keywords, but the residual
  false-negative and false-positive rates are not estimated (p. 10).
  [🤖]
- **Broad, asymmetric dictionaries:** The YouTube *rachadinha* category
  combines many generic corruption terms, whereas the press series uses
  only the narrow case label. Cross-corpus differences can therefore
  reflect measurement as well as agenda divergence (pp. 10-11). [🤖]
- **Case selection:** Three substantively motivated cases illustrate
  possible mechanisms but cannot estimate how often each pattern occurs
  across political events or the full channel corpus (p. 11). [🤖]
- **No formal content-coding protocol:** The paper does not report a
  codebook, second coder, reliability statistic, blinded coding, or a
  reproducible classifier for the manually interpreted narratives
  (pp. 10-27). [🤖]
- **Views are not audience effects:** Circle size and example view counts
  indicate recorded popularity but not causal exposure, persuasion,
  recommendation amplification, or unique audience reach (pp. 11-27).
  [🤖]
- **One news benchmark:** *Folha de S.Paulo* supplies a consistent
  national-news reference, but one newspaper cannot represent all
  Brazilian news agendas, television coverage, alternative media, or
  off-platform political discussion (pp. 8, 10; p. 30 n. 4). [🤖]
- **Country is not language:** The paper is valuable evidence about a
  Brazilian political subsystem. It is not a representative study of
  Portuguese-language YouTube globally, and it cannot support
  Portuguese platform-wide content or view-share estimates (pp. 8-11,
  30). [🤖]

## Temporal Scope

The video window begins in the 2018 Brazilian election cycle and ends in
September 2021. It crosses YouTube's 2019 recommendation-policy changes,
but the study analyzes uploads and transcripts rather than recommendation
outputs, so it cannot estimate pre/post algorithm effects (pp. 10-11).
[🤖]

The corpus predates the mature Shorts era and the 2022 Brazilian general
election. Its findings are best treated as evidence about long-form
political-channel discourse during the rise and early presidency of Jair
Bolsonaro, not as a timeless model of Brazilian or Portuguese YouTube.
[🤖]

## Key Quotes

> "Nem todos os vídeos contam com transcrição automática habilitada, o que diminuiu o segundo recorte do banco de dados para 299.470 vídeos." (p. 10) [🤖]

> "A primeira das tendências encontradas no estudo é a sugestão de que existe algum tipo de coordenação para a publicação em massa de um mesmo argumento." (p. 26) [🤖]

## Relation to This Project

- **Methods companion:** A useful contrast case for purposive
  subsystem mapping. It makes ideology and relevance criteria explicit,
  but the project should add discovery-recall diagnostics, transcript-
  missingness analysis, independent coding, and formal coordination
  baselines. [PROJECT] [🤖]
- **Paper 1 (attention economy):** The paper supplies no denominator for
  total Brazilian or Portuguese-language views. Its isolated video view
  counts cannot be converted into attention shares. [PROJECT] [🤖]
- **Paper 2 (mobility):** No user-level viewing histories or audience
  transitions are observed. [PROJECT] [🤖]
- **Study 3 (media system):** Strongly relevant as a map of narrative
  production and cue-taking in a Brazilian far-right media subsystem,
  especially the distinction between leader-cued and community-tested
  responses. [PROJECT] [🤖]
- **Study 5 (cross-language):** Useful Portuguese/Brazilian benchmark
  for topic-specific political supply, but only after separating country,
  language, ideology, and platform-population estimands. [PROJECT] [🤖]
- **Study 9 (inauthentic networks):** The temporal/content patterns can
  motivate coordination tests, but they are labels to validate rather
  than ground-truth proof of covert coordination. [PROJECT] [🤖]

## Testable Expectations for the Census

1. Within Brazilian Portuguese political content, view-weighted
   attention may be concentrated among a much smaller set of established
   channels than the 307-channel supply frame suggests; this remains an
   open hypothesis because Felitti does not report the corpus view
   denominator. [PROJECT] [🤖]
2. Event-linked uploads from Bolsonaro-aligned channels should show
   bursts of semantic convergence after salient political cues, with
   faster convergence when a prominent movement leader supplies a frame
   than when channels initially test competing frames. [PROJECT] [🤖]
3. If the "shelf" mechanism generalizes, previously used rival-scandal
   frames should recur more quickly after ideologically threatening news
   than entirely novel defensive narratives. [PROJECT] [🤖]
4. Transcript availability should vary systematically by channel size,
   video format, and period; if so, transcript-only studies will describe
   a different estimand from all uploads or view-weighted attention.
   [PROJECT] [🤖]
5. A platform-wide Portuguese sample should contain far more nonpolitical,
   non-Brazilian, small-channel, and low-view content than this purposive
   Brazilian political corpus. [PROJECT] [🤖]

## Linked Claims

- No existing cross-cutting claim currently treats this case-study
  inference as platform-wide evidence. The source is incorporated at the
  theme and method levels with its country, ideology, transcript, and
  denominator limits explicit. [🤖]

## Cross-References

- **Themes:** [[news_ecosystem]], [[cross_linguistic_variation]]
- **Methods:** [[channel_classification]], [[ideology_estimation]]
- **Debates:** _(none)_
- **Related sources:** [[paolillo_et_al_2019]], [[munger_phillips_2022]], [[ribeiro_et_al_2020]]
