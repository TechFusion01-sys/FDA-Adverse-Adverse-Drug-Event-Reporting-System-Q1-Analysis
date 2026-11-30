Drug Safety Signal Detection from FDA FAERS (2026 Q1)
Screening 397,000+ spontaneous adverse event reports to find drug–reaction pairs that deserve a closer safety review.
Stack: MySQL · Python (pandas, SciPy, SQLAlchemy) · Power BI
![Pipeline](docs/images/pipeline.png)
Why this project
Pharmacovigilance teams receive far more adverse event reports than they can read one by one. A disproportionality analysis asks a simple question for every drug–reaction pair: is this reaction reported with this drug noticeably more often than with other drugs? Pairs that stand out become signals – hypotheses that a clinician then reviews.
Results at a glance (FAERS 2026 Q1)
Step	Count
Cases with at least one suspect drug (PS/SS)	397,209
Drug–reaction pairs with ≥ 3 cases	243,503
Pairs in the "reliable" tier (Evans + strict ROR + FDR)	125,626
Final screened signals (clinical events, no polypharmacy clusters)	23,997 (836 drugs, 1,543 reactions)
Priority signals in the dashboard (cases ≥ 50 and PRR ≥ 5)	3,164
The pipeline independently surfaced associations that are already described in the literature or in product information, for example medroxyprogesterone and meningioma, semaglutide with gastrointestinal events and optic ischaemic neuropathy and abaloparatide with palpitations and increased heart rate. These are used as a plausibility check, not as proof.
Dashboard
Reaction Summary	Drug Drill Down	Signal Detection
![](docs/images/dashboard_1_reaction_summary.png)	![](docs/images/dashboard_2_drill_down_semaglutide.png)	![](docs/images/dashboard_4_signal_detection.png)
Home page and case study
Home	Drug Drill Down: medroxyprogesterone
![](docs/images/dashboard_0_home.png)	![](docs/images/dashboard_3_drill_down_medroxyprogesterone.png)
Evidence from the pipeline
MySQL checks
Check	Screenshot
Rows loaded per raw table	![](docs/images/mysql_01_table_row_counts.png)
`drug_cases`: 675,771 rows, 616,312 distinct pairs, 397,209 cases	![](docs/images/mysql_03_drug_cases_distinct.png)
2x2 sanity check: 243,503 pairs, no wrong or negative cells	![](docs/images/mysql_04_2x2_sanity_check.png)
Final table: 23,997 signals, 836 drugs, 1,543 reactions	![](docs/images/mysql_06_final_signals_count.png)
Python steps (dry runs)
Step	Screenshot
`01_signals_v2.py`: 243,503 rows scored, tier counts	![](docs/images/python_01_signals_tiers.png)
`02_pt_suggest.py`: suggested reaction categories	![](docs/images/python_02_pt_suggest.png)
`03_pt_refine.py`: improved rules	![](docs/images/python_03_pt_refine.png)
`04_pt_load.py`: category table preview	![](docs/images/python_04_pt_load.png)
Full write-up with methods, case studies and limitations: docs/FAERS_Signal_Detection_Report.docx
Method in short
For each pair a 2×2 table of distinct cases is built:
	Reaction Y	Not Y
Drug X	a	b
Other drugs	c	d
PRR = [a/(a+b)] / [c/(c+d)] and ROR = (a·d)/(b·c), both with 95 % confidence intervals (0.5 is added to all cells only when a cell is zero, and only for these two ratios).
Tests use the original counts: Yates-corrected chi-square, a one-sided Fisher exact test (H₀: odds ratio = 1, H₁: odds ratio > 1) and Benjamini–Hochberg false-discovery-rate control across 243,503 tests.
Evans criteria (a ≥ 3, PRR ≥ 2, chi-square ≥ 4) and a strict criterion (ROR lower 95 % limit > 1) must both hold, plus FDR < 0.05.
Tiers: reliable = all of the above with a ≥ 5 and the drug having ≥ 30 cases; exploratory = same with fewer cases.
Noise removal: reaction terms are grouped into categories (clinical event, possible indication, lack of efficacy, product/device/dosing, nonspecific, procedure/context) by simple rules; only clinical events are kept. Reactions that appear mainly in reports listing many suspect drugs (average ≥ 5) are flagged as polypharmacy clusters and removed.
Disproportionality is not causality. See the limitations section of the report.
Repository layout
```
sql/      01_prepare_tables.sql   narrow tables and the 2x2 inputs
          02_quality_checks.sql   row counts and sanity checks (expected values are in the comments)
          03_final_signals.sql    final screened table used by Power BI
python/   00_load_faers.py        load the raw FAERS ASCII files into MySQL
          01_signals_v2.py        PRR / ROR / tests / tiers  -> table signal_results_v2
          02_pt_suggest.py        suggest a category per reaction term -> CSV
          03_pt_refine.py         improved rules on that CSV
          04_pt_load.py           load categories -> table pt_category
          05_export_final_signals.py   export final_signals to CSV
          optional/audit_readonly.py   compares chi-square variants (read-only)
data/     final_signals.csv       the final screened signals (put the exported file here)
docs/     report and screenshots
```
How to run
Download the FAERS quarterly ASCII files from the FDA FAERS page (raw data is not stored in this repository).
Create a MySQL database named `faers_pharmacovigilance`, then `pip install -r requirements.txt`.
`python python/00_load_faers.py <ASCII folder> 26Q1`
Run `sql/01_prepare_tables.sql`, then the checks in `sql/02_quality_checks.sql`.
`python python/01_signals_v2.py`
`python python/02_pt_suggest.py`, `03_pt_refine.py`, `04_pt_load.py`
Run `sql/03_final_signals.sql`, then `python python/05_export_final_signals.py`.
Safety by design: every script creates new tables or files and stops if they already exist; nothing is overwritten. Scripts 01–04 have a `DRY_RUN = True` switch that only prints results. The password is read from the `FAERS_DB_PASSWORD` environment variable or typed at the prompt; it is never stored in code.
Limitations
Spontaneous reports have no denominator, under-reporting and reporting bias (for example media or legal attention can inflate counts); indication and co-medication can masquerade as side effects; only one quarter is analysed; reaction categories were assigned by rules, not manual review; small counts give wide confidence intervals. Every signal is a hypothesis for clinical review.
Author
Muhammad Shahan, Pharm D, moving into healthcare and pharma analytics.
