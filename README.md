# Flare-risk prediction review: search and screening data

Supplementary data for the paper *A Comparative Analysis of Data, Models, and Validation in Personalised Flare-Risk Prediction* (R. Kumar, Vijayakumari G, R. Bhatnagar, S. Reddy).

## Search
- Databases: Scopus (7 queries, S-A to S-G; title, abstract and keywords) and IEEE Xplore (3 queries, I-1 to I-3; all metadata).
- Date of search: 9 December 2026. Publication years 2016 to 2026, English; Scopus document types article, conference paper and review.
- Exact query strings and record counts: `queries/queries_scopus.csv`, `queries/queries_ieee.csv`.

## Flow (PRISMA 2020)
| Stage | Records |
|---|---|
| Identified (Scopus 1,479; IEEE Xplore 47) | 1,526 |
| Duplicates removed | 130 |
| Screened by title and abstract | 1,396 |
| Excluded at screening | 1,273 |
| Assessed for eligibility | 123 |
| Excluded at eligibility (no abstract or full text to assess) | 10 |
| Included primary studies | 113 |

Counts are computed from the per-record decisions in `screening/screening_decisions.csv` (`screening/prisma_counts.json`). Screening used a fixed rule set with AI-assisted reading of titles and abstracts.

Exclusion reasons: E1 disease or topic out of scope; E2 no flare, relapse or activity model; E3 imaging, endoscopy or histology; E4 omics or biomarker only; E5 protocol, editorial, retraction or case report; E6 review not on digital monitoring or prediction; E7 cross-sectional diagnosis; E8 treatment trial, drug response or tapering; E9 duplicate found at screening; E10 review kept as background; E11 no abstract or full text available to assess the study (applied at eligibility).

## Files
- `included_studies.csv`: the 113 included studies (55 prediction, 43 monitoring, 15 data acquisition) with year, disease, data source, title, venue, DOI and source database. `cited_in_paper` marks the 71 studies cited in the paper: the 35 prediction studies that report both the sample size and a result (Table 3 of the paper), the monitoring and data-acquisition studies from 2024 to 2026, and the studies discussed in the text or plotted in the figures. The other 42 are listed here only. `n_reported` and `result_reported` give the sample size and headline result (NR = not reported); `value_source` says whether they come from the abstract or, for five studies, the full text.
- `study_summaries.md` and `study_summaries.csv`: a short summary of each of the 113 included studies (aim, data and cohort, method, main finding), written in our own words from the title and abstract, with the fields of `included_studies.csv`. R0987 had no abstract in the export and is summarised from its full text.
- `screening/screening_decisions.csv`: one row per screened record with the decision and reason code.
- `screening/duplicates_removed.csv`: the 130 duplicates and the record each was merged into.

Abstracts are not included, because the database terms do not allow redistributing them; they can be retrieved by DOI.
