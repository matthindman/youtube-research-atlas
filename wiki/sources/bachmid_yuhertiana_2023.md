---
source_id: bachmid_yuhertiana_2023
type: source-card
status: machine-draft
evidence_tier: primary_empirical
title: "Pengaruh Viewer dan Subscriber terhadap Pendapatan Youtuber Indonesia"
authors:
  - "Bachmid, Muhammad Faisal"
  - "Yuhertiana, Indrawati"
year: 2023
venue: "ETNIK: Jurnal Ekonomi–Teknik"
doi: null
temporal_scope: "Social Blade channel metrics recorded for March 1-31, 2023"
themes:
  - creator-economy
  - cross-linguistic-variation
project_modules:
  - mobility
census_papers:
  - paper1-attention-economy
  - paper2-mobility
  - study5-cross-language
census_relevance: medium
verification:
  machine_extracted: 16
  human_checked: 0
  publication_ready: 0
  needs_citation: 0
last_updated: 2026-07-15
---

# Bachmid and Yuhertiana (2023) - Viewer, Subscriber, and Estimated Income Among Indonesian YouTubers

## Full Citation

Bachmid, Muhammad Faisal, and Indrawati Yuhertiana. 2023. “Pengaruh Viewer dan Subscriber terhadap Pendapatan Youtuber Indonesia.” *ETNIK: Jurnal Ekonomi–Teknik* 2(6): 549-561. [🤖]

## One-Sentence Contribution

The article analyzes a highly selected set of 98 large Social Blade-listed Indonesian channels and reports that March view counts, but not subscriber counts, predict a Social Blade-derived income proxy; because that proxy is itself calculated from views, the result is mainly evidence about the provider’s estimating rule rather than realized creator earnings (pp. 552-557). [🤖]

## Research Question

The authors ask whether “viewer” and subscriber metrics affect the income of Indonesian YouTubers (p. 549). [🤖]

## Data, Sample, Geography, and Period

- **Provider and observation window:** The authors collected secondary data from SocialBlade.com for March 1-31, 2023, including “total view,” total subscribers, and total income (p. 552). [🤖]
- **Declared population:** The paper reports a population of 4,561 “Indonesian YouTubers” on Social Blade (p. 552). It does not explain how Social Blade assigned country, whether the population was a ranked list, whether inactive or organizational channels were eligible, or when the population count was obtained. [🤖]
- **Sample:** The authors describe non-probability purposive sampling and then say that a sample of 98 was obtained using the Slovin formula (p. 552). They do not state a purposive inclusion rule, draw mechanism, sampling fraction, error tolerance, replacement rule, or list of sampled channels. The sample therefore cannot be reconstructed as a probability sample from the stated population. [🤖]
- **Elite-channel selection:** The smallest reported subscriber count is 6.93 million and the largest is 31 million (p. 553). Whatever its exact construction, the analyzed set is an elite-channel slice, not a representative sample of 4,561 Indonesian channels. [🤖]
- **Geography and language:** “Indonesian” is a Social Blade/country framing, not a language classification. The paper performs no spoken-language, title-language, audience-country, or creator-nationality coding. It also explicitly notes that the sample includes television companies such as Indosiar, Trans7, Trans TV, RCTI, and SCTV alongside individual and hybrid creator organizations (pp. 553-554). [🤖]

## Construct Audit

### “Viewer”

The independent variable is a count of views, not a count of unique viewers. The paper alternates between *viewer*, *audience*, and “total view,” but never defines a unique-person measure (pp. 549, 552-553). [🤖]

The March 1-31 collection window suggests a period-specific Social Blade view total, but the article does not state clearly whether it uses views accrued during March or the channel’s lifetime cumulative-view stock as observed during March. It should therefore be cited as a March 2023 channel-level view metric, not as unique audience size and not confidently as lifetime views (p. 552). [🤖]

### Subscriber

Subscriber count is a contemporaneous channel-level stock. The reported range of 6.93 million to 31 million makes clear that the design concerns very large channels (p. 553). The paper does not account for hidden subscriber counts, subscriber acquisition timing, or subscriber activity. [🤖]

### “Income”

The dependent variable is not creator-reported income, AdSense records, or observed payment data. The authors acknowledge that only creators and YouTube can observe actual earnings and instead use Social Blade’s estimate based on a range of $0.25-$4.00 per 1,000 views (pp. 554, 557). [🤖]

Although Social Blade supplies a range, the WarpPLS model requires one number per channel. The paper does not document a midpoint, lower-bound, upper-bound, currency-conversion date, or other scalar transformation. The reported examples strongly indicate use of the lower bound: the maximum “income” of Rp1,271,889,000 is paired with 346,657,617 views, and the text states that income is calculated by multiplying each 1,000 views by the $0.25-$4.00 range (p. 554). [🤖]

This creates a fundamental dependence between predictor and outcome. A view-generated earnings estimate regressed on the view count that generated it will necessarily produce an extremely strong view coefficient. The model cannot establish a substantive revenue effect independent of Social Blade’s conversion rule (pp. 554-557). [🤖]

## Methods and Model Specification

The paper estimates a WarpPLS 7.0 path model with three single-indicator constructs: views (X1), subscribers (X2), and estimated income (Y) (pp. 552, 554-557). [🤖]

The authors report single-indicator loading, AVE, composite-reliability, and Cronbach-alpha values of 1.000 for each construct (pp. 554-556). These values follow from treating each construct as its sole indicator; they do not independently validate the measures or show that the Social Blade income proxy captures realized creator income. [🤖]

The discriminant-validity table reports correlations of 0.973 between views and income, 0.173 between views and subscribers, and 0.188 between subscribers and income (p. 555). Calling the view and income constructs discriminantly valid is especially difficult to sustain given both the 0.973 correlation and the view-based construction of the income proxy. [🤖]

The structural model reports R² = 0.950 and adjusted R² = 0.949 for estimated income (p. 556). The article does not report global WarpPLS fit indices, nonlinear/warping settings, missing-data handling, outlier treatment, transformations, variance-inflation diagnostics, bootstrap/resampling details, or a model equation. [🤖]

## Main Findings

1. The standardized path from views to estimated income is 0.968 with reported p = 0.001 (pp. 556-557). Because the dependent variable is derived from views, this is principally a validation of the estimate’s arithmetic construction, not evidence that additional observed viewers causally increase actual creator earnings. [🤖]
2. The standardized subscriber path is 0.029 with reported p = 0.387, so the paper’s subscriber hypothesis is rejected (pp. 556-557). The positive sign alone is not evidence of an effect. [🤖]
3. Views and subscribers jointly account for a reported 95.0% of variance in the income proxy (p. 556). This high R² is expected once the outcome is calculated from one predictor. [🤖]
4. The paper reports mean March view metric of 59,620,679 and a range from 532,676 to 346,657,617, while subscriber counts average 12,053,367 (pp. 553-554). These are descriptive statistics for the selected elite set only. [🤖]
5. The article observes that large television organizations and individual creators coexist among highly subscribed Indonesian-listed channels, and that the top subscriber position is held by an individual creator rather than a television company (pp. 553-554). The design does not formally compare organizational types. [🤖]

## What the Source Can and Cannot Support

### Can support

- Social Blade’s Indonesian channel listings contained at least 4,561 entities under the authors’ stated frame in early 2023, while the analyzed 98-channel set consisted of extremely large channels (pp. 552-553). [🤖]
- Country-listed Indonesian channels in this elite set included both individual creators and major television organizations (pp. 553-554). [🤖]
- Subscriber count added little conditional association with a view-derived income estimate after views were included in this specific model (pp. 556-557). [🤖]
- Provider-estimated earnings can be mechanically entangled with public attention metrics, making apparently strong “income effects” tautological (pp. 554-557). [🤖]

### Cannot support

- The population distribution of Indonesian-language YouTube channels, videos, views, or income. [🤖]
- A representative estimate for Indonesian creators, because selection into the 98 channels is not reproducible and the observed subscriber floor is 6.93 million. [🤖]
- Unique viewer counts or audience reach: the metric is channel views. [🤖]
- Actual creator revenue, revenue inequality, CPM, RPM, sponsorship income, or profitability. [🤖]
- A causal effect of views or subscribers on earnings. The design is cross-sectional and the earnings proxy is generated from views. [🤖]
- A clean “individual creator” result. Organizational type is discussed informally but neither defined with coding rules nor used as a modeled variable. [🤖]

## Limitations / Scope Conditions

The main limitation is construct circularity: Social Blade estimated income is calculated from views, then modeled as an outcome of views (pp. 554-557). [🤖]

Selection is also under-specified. “Purposive,” “Slovin,” and a 98-channel sample are reported together without a reproducible rule, and the very high subscriber floor indicates severe restriction to the head of the distribution (pp. 552-553). [🤖]

The article’s country label should not be converted into a language label. Major broadcast channels are included, and neither content language nor audience location is measured (pp. 553-554). [🤖]

All three constructs are single indicators. The resulting perfect reliability and AVE statistics are mathematical properties of the specification, not external evidence of construct validity (pp. 554-556). [🤖]

## Relation to This Project

- **Paper 1 (attention economy):** Useful mainly as a warning that income proxies derived from views cannot independently test conversion from attention to revenue. The elite subscriber floor also illustrates how head-only samples differ from a platform-wide census. [PROJECT]
- **Paper 2 (mobility):** Does not identify creator mobility because it has one cross-sectional month and no transitions, entry, exit, or realized-income observations. [PROJECT]
- **Study 5 (cross-language):** Adds a country-specific Indonesian example, but supplies no Indonesian-language denominator or view-share benchmark. It should not be treated as language-community evidence. [PROJECT]
- **Institutional-attention comparisons:** The informal presence of individual creators, hybrid creator firms, and television companies motivates organizational coding, but the paper offers no robust definition that the project can directly adopt. [PROJECT]

## Linked Claims

- `claim_creator_economy_view_derived_income_is_not_independent_revenue`
- `claim_cross_linguistic_country_listings_are_not_language_samples`

## Cross-References

- **Themes:** [[creator_economy]], [[cross_linguistic_variation]]
- **Methods:** _(none yet)_
- **Debates:** _(none yet)_
- **Related sources:** [[verwiebe_et_al_2025]], [[socialblade_docs_2025]]
