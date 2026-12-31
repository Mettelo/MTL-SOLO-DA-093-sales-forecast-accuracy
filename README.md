# Retail Sales Forecast Accuracy

**Project:** MTL-SOLO-DA-093 · **Solo** · Retail · commercial planning analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–9 hours

## 1. The case study

You are the analyst commissioned by the **Demand Planning Manager**. Planners need a dependable baseline for monthly retail volume planning. Two simple seasonal methods are competing; assess their out-of-sample accuracy before adopting either.

**Business decision:** Select a baseline for planning and identify which months require contingency review.

This is a simulated business commission using real public data, not a claim of work commissioned by the data publisher. One participant owns all stages; no team, paid cloud service or advanced machine learning is required.

**Scope:** ONS Great Britain retail volume index J5DD, non-seasonally adjusted, all retailers including fuel, Jan 2017–Dec 2025; historical index, not company sales. Fixed origin Dec 2024.

## 2. Get the data first

## Exact input files

| Local filename | Official source |
|---|---|
| `j5dd_2017_2025.csv` | [Open/download](https://www.ons.gov.uk/generator?format=csv&uri=%2Fbusinessindustryandtrade%2Fretailindustry%2Ftimeseries%2Fj5dd%2Fdrsi) |

**Publisher page:** [Source and documentation](https://www.ons.gov.uk/businessindustryandtrade/retailindustry/timeseries/j5dd/drsi)

**Fallback:** [Publisher or documented alternative](https://www.ons.gov.uk/businessindustryandtrade/retailindustry/datasets/retailsales)

**Expected size/scope:** Included 108-month CSV (<3 KB), derived from ONS published table, release 18 Dec 2026.

No download required: data/raw/j5dd_2017_2025.csv is supplied. Alternative: open series page > Full unfiltered time series > CSV; keep monthly labels Jan 2017–Dec 2025 (ignore quarterly/annual rows). A later vintage may differ; document it and use the supplied fixed extract for comparable submissions.

**Required data fields:** month (YYYY-MM), volume_index (numeric, published index).

**Licence and attribution:** ONS, Open Government Licence v3.0. Contains public sector information licensed under the OGL v3.0. https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/

**Data readiness (31 December 2026):** READY — a fixed, real-source CSV is included.


Read [download guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md) before importing. Start directly with the included CSV. Raw data goes in `data/raw/`. 

## 3. Questions to answer

Q1 — Which baseline has lower 2025 MAE?

Q2 — Which has lower MAPE and bias?

Q3 — Where are the largest errors?

Q4 — What seasonal pattern matters for planning?

Q5 — Which method and monitoring process should be adopted?

## 4. How to complete the project

1. Check 108 consecutive months, sort dates and plot historical seasonality.
2. Use 2017–2024 for context/training and lock 2025 as unseen test; forecast each 2025 month from the matching 2024 month (A) and average matching months 2022–2024 (B).
3. For each test month compute predicted minus actual, absolute error and absolute percentage error; calculate MAE, MAPE and mean signed bias by method.
4. Compare monthly errors, total MAE and bias; take lowest MAE unless business trade-off is documented. Do not tune on 2025.
5. Recommend selected method and three months to investigate, with practical threshold based on historical errors.

**Illustrative calculation (fictional numbers):** Actual 100 and forecast 104 gives signed error +4, absolute error 4, APE 4%; positive bias means overforecast.

Recommended tools: Excel/LibreOffice for small CSVs, Power Query for JSON and workbooks, or Python/pandas or SQL. Choose one reproducible workflow; Power BI is optional for visuals, not a requirement.

## 5. Deliverables

| ID | Deliverable and exact submission location | Minimum acceptance |
|---|---|---|
| D1 | `docs/01-discovery/analysis_plan.md` + completed `data/source_manifest.csv` | Decision, Q1–Q5, scope, source URLs, actual download date and version, row counts, exclusions and data limitations. |
| D2 | `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql` plus import/run instructions; `data/processed/clean_data.csv` | Repeatable source-to-clean-to-output workflow; cleaned grain: one calendar month; fields as specified below. |
| D3 | `outputs/summary.csv` + `outputs/report.pdf` (or `report.md`) + editable analysis file | All Q1–Q5 answered with correct values, counts, denominators; three relevant visuals: Historical seasonal trend, actual vs two forecasts, absolute error by month. |
| D4 | `docs/03-validation/test_results.csv` + `outputs/quality_log.csv` | T1–T5 passed or exception justified; at least five traced source checks; corrections/exclusions logged. |
| D5 | `outputs/recommendations.md` | 2–3 decision-ready actions, each with evidence, owner, timeframe, follow-up KPI and limitation. |
| D6 | `submission/FINAL_SUBMISSION.md` | Link to own repo/workspace; run instructions, file links, source credit and self-assessment; no raw restricted files. |

Clean CSV columns: `month,volume_index`.

Summary CSV columns: `month,actual,seasonal_naive,three_year_seasonal_mean,error_naive,error_mean,absolute_error_naive,absolute_error_mean`.

Quality log columns: `check_id,issue,affected_rows,action,evidence`.


## 6. Acceptance and success

T1 — 108 distinct contiguous months; 12 test rows.

T2 — Every forecast uses only values observed through Dec 2024; no test leakage.

T3 — All actual values positive; MAPE denominator actual.

T4 — Recalculate at least five errors; metric summary agrees with detail.

T5 — Plot actual vs forecasts and document retrospective revised-data limitation.

Success means evidence is complete, traceable, repeatable and actionable. No target business improvement is assumed from historical data. Read [acceptance criteria](project/ACCEPTANCE_CRITERIA.md) and [assessment rubric](project/ASSESSMENT_RUBRIC.md).

## 7. Where to work

- [Getting started](project/GETTING_STARTED.md) and [local build](project/LOCAL_BUILD_GUIDE.md)
- [Business context](project/BUSINESS_CONTEXT.md) and [project brief](project/PROJECT_BRIEF.md)
- [Data sources](data/DATA_SOURCES.md), [download guide](data/DOWNLOAD_GUIDE.md), [source register](data/SOURCE_REGISTER.md)
- [Deliverables](project/DELIVERABLES.md), [traceability](project/REQUIREMENTS_TRACEABILITY.md), [success metrics](project/SUCCESS_METRICS.md)
- [Analysis](analysis/README.md), [outputs](outputs/README.md), [tests](tests/README.md)

## 8. Submission

Use your own authorised workspace/repository; preserve the original Mettelo brief. Complete [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission](submission/FINAL_SUBMISSION.md). Do not share private data, raw restricted files or credentials. Credit Mettelo as the project brief and the original publisher as data source.
