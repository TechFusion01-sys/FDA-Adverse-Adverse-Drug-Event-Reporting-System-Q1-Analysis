# Drug Safety Signal Detection from FDA FAERS (2026 Q1)

An exploratory pharmacovigilance project that screens spontaneous adverse event reports for drug–reaction pairs that may warrant further safety review. It combines a MySQL and Python analysis pipeline with a Power BI dashboard.

> **Important:** Disproportionality does not prove incidence, clinical risk, or causation. Results are reporting patterns and hypotheses for follow-up, not clinical conclusions.

The complete project report, including methods, case studies, figure captions, limitations, and references, is available in [FAERS_Signal_Detection_Report.docx](FAERS_Signal_Detection_Report.docx).

## Data source and scope

The analysis uses the FDA's [FAERS quarterly ASCII data files](https://www.fda.gov/drugs/fdas-adverse-event-reporting-system-faers/fda-adverse-event-reporting-system-faers-latest-quarterly-data-files) for 2026 Q1. FAERS is a spontaneous-reporting system; its reports do not provide a population denominator.

| FAERS table | Rows loaded | Contents |
| --- | ---: | --- |
| DEMO | 397,224 | Case reports and demographics |
| DRUG | 1,703,210 | Drugs listed in reports |
| REAC | 1,330,675 | Reactions coded as MedDRA preferred terms |
| OUTC | 291,580 | Reported outcomes |

The analysis includes primary suspect (PS) and secondary suspect (SS) drugs, identifies drugs by active ingredient (`prod_ai`), and counts distinct cases rather than rows. The DEMO table contains 397,224 distinct case IDs; 397,209 cases contain at least one PS or SS drug.

## Analytical workflow

1. Load the quarterly FAERS ASCII files into MySQL.
2. Prepare narrow case–reaction and case–suspect-drug tables. Quality checks verify distinct-pair counts and the 2×2 table totals.
3. For each drug–reaction pair, construct a 2×2 table from distinct cases:

   |  | Reaction reported | Reaction not reported |
   | --- | ---: | ---: |
   | Drug is suspect | a | b |
   | Other drugs are suspect | c | d |

4. Calculate disproportionality measures and statistical tests for candidate pairs.
5. Categorize reactions using keyword rules and filter out non-clinical-event categories, polypharmacy clusters, and the copper intrauterine device entry.
6. Apply final screening criteria and load the resulting pairs into the Power BI dashboard for review.

## Disproportionality methodology

The proportional reporting ratio (PRR) compares the share of reports for a drug that include a reaction with the corresponding share for other drugs:

`PRR = [a / (a + b)] / [c / (c + d)]`

The reporting odds ratio (ROR) compares the reaction-reporting odds:

`ROR = (a × d) / (b × c)`

These are measures of **disproportionate reporting**, not incidence or clinical risk. The analysis calculates 95% confidence intervals. When a 2×2 table has a zero cell, 0.5 is added to each cell only for PRR, ROR, and their intervals; the tests use the original counts.

For each of 243,503 candidate pairs, the report describes a one-sided Fisher exact test, Yates-corrected chi-square, and Benjamini–Hochberg false-discovery-rate (FDR) adjustment (`q < 0.05`). A pair must meet the Evans criteria (`a ≥ 3`, `PRR ≥ 2`, and chi-square `≥ 4`), a strict ROR criterion (lower 95% confidence limit `> 1`), and the FDR threshold to pass the statistical screen. Passing pairs are classified as:

- **Reliable:** at least 5 cases for the pair and at least 30 cases for the drug.
- **Exploratory:** passes the statistical criteria but does not meet the reliable-tier case thresholds.

The final screening additionally retains reliable pairs with at least 10 pair cases, at least 100 drug cases, and a PRR lower 95% confidence limit above 1. It keeps rule-categorized clinical events, removes reaction terms associated with an average of at least five suspect drugs per case, and excludes COPPER, which the report identifies as an intrauterine device rather than a drug.

## Key findings

| Stage | Reported result |
| --- | ---: |
| Cases with at least one suspect drug | 397,209 |
| Drug–reaction pairs with at least 3 cases | 243,503 |
| Pairs in the reliable statistical tier | 125,626 |
| Final screened clinical-event pairs | 23,997 across 836 drugs and 1,543 reactions |
| Priority pairs shown by the dashboard filters (at least 50 cases and PRR at least 5) | 3,164 |

The report discusses several observed associations as plausibility checks against existing product information or regulatory discussions—not as validation of causality:

- **Medroxyprogesterone acetate and meningioma:** 1,194 meningioma reports among 1,496 reports for the drug. The report notes that publicity or legal attention could affect reporting and treats this as a possible reporting-bias concern, not a finding about cause.
- **Semaglutide:** gastrointestinal reactions are prominent; optic ischaemic neuropathy appears among the high-PRR pairs (200 cases, PRR 347.8). The report notes the relevant regulatory review and cautions that rare-event PRRs can be large.
- **Abaloparatide:** increased heart rate (1,387 cases; PRR 21.0) and palpitations (1,216 cases; PRR 16.7) are among the reported pairs discussed.

These examples are screening results from spontaneous reports and require independent clinical assessment.

## Dashboard

The screenshots below are the four dashboard views included in this repository.

### Home

![Power BI dashboard home page introducing the FAERS 2026 Q1 project and its analysis pages](Faers.Home.png)

*Home page presenting the project and navigation to the analysis views.*

### Reaction Summary

![Reaction Summary dashboard page with overview counts, common reactions, and top drug–reaction pairs](Faers.Reaction%20Summary.png)

*Reaction Summary: screened-data overview, reactions by number of drugs and cases, and example drug–reaction pairs.*

### Drug Drill Down

![Drug Drill Down dashboard page with semaglutide selected and reactions ranked by cases and PRR](Faers.Drug%20Drill.png)

*Drug Drill Down: semaglutide selected, with report counts and reactions ranked by frequency and PRR.*

### Signal Detection

![Signal Detection dashboard page plotting priority drug–reaction pairs by case frequency and PRR](Faers.Signal%20Detection.png)

*Signal Detection: priority pairs plotted by case frequency and PRR, alongside a review table.*

## Tools

- **MySQL** for loading FAERS data, preparing analysis tables, and running data-quality checks.
- **Python** for scoring and filtering pairs; the existing project notes specify pandas, SciPy, and SQLAlchemy.
- **Power BI** for interactive summary, drug-level, and signal-detection views.

## Reproduce or use the project

Raw FAERS data are not included. Download the appropriate quarterly ASCII files from the [FDA FAERS data page](https://www.fda.gov/drugs/fdas-adverse-event-reporting-system-faers/fda-adverse-event-reporting-system-faers-latest-quarterly-data-files). The report documents the 2026 Q1 workflow and the original README records these execution steps:

1. Create a MySQL database named `faers_pharmacovigilance`.
2. Load the ASCII files with `python/00_load_faers.py <ASCII folder> 26Q1`.
3. Run `sql/01_prepare_tables.sql` and `sql/02_quality_checks.sql`.
4. Run `python/01_signals_v2.py`, then `python/02_pt_suggest.py`, `python/03_pt_refine.py`, and `python/04_pt_load.py`.
5. Run `sql/03_final_signals.sql`, then `python/05_export_final_signals.py` to export the data used by the dashboard.

**Availability note:** this repository checkout currently contains the README, report, and four screenshots only; the referenced Python scripts, SQL files, dependency manifest, exported data, and Power BI project are not included. The steps above document the intended workflow but cannot be run from this checkout alone. The report states that the scripts create new outputs without overwriting existing ones and do not store the database password in code.

## Limitations and interpretation

- FAERS has no denominator and is subject to under-reporting. The analysis cannot estimate incidence or risk.
- Reporting can be affected by publicity, litigation, or label changes. Such reporting bias can increase counts without establishing a change in underlying occurrence.
- Confounding by indication can make the condition being treated appear as a reaction. The FAERS indication file was not used.
- Confounding by co-medication can link a reaction to a drug that did not cause it.
- Reaction categories were assigned by keyword rules and were not manually reviewed. The polypharmacy threshold is a judgment call.
- Only one quarter is analyzed. Drug names were normalized by trimming and upper-casing, so some salt or brand variants may remain split.
- Case-count and PRR thresholds are screening choices, not clinical or causal tests; low counts can produce unstable estimates and wide confidence intervals.

Disproportionality does not prove incidence, clinical risk, or causation. Every candidate signal needs clinical review against appropriate evidence, such as product information, literature, and case narratives.

## Author

Muhammad Shahan, Pharm D
