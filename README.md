# Retail Sales Forecast Accuracy

**Project:** MTL-SOLO-DA-093 · **Solo** · Retail · commercial planning analyst · **Level:** beginner–intermediate · **Estimated effort:** 6–9 hours

## 1. The problem you will solve
You are a solo analyst reporting to the **Demand Planning Manager** in a simulated commission using real published data.

Demand planners need one simple, reproducible baseline for monthly Great Britain retail volume planning. They cannot choose on a fitted trend: the decision is which baseline delivers lower out-of-sample error in 2025 and which months warrant contingency review, using a fixed retrospective ONS release.

**Decision and success outcome:** Select the method with lower 2025 MAE (tie within 0.01 index points: lower absolute bias, then seasonal naive). Identify three largest absolute-error months for the selected model. Propose a monthly review alert using a transparent threshold from the selected model's retrospective error (e.g., its 2025 MAE), explicitly not a validated future threshold.

**Scope:** ONS Great Britain retail volume index J5DD, non-seasonally adjusted, all retailers including fuel, Jan 2017–Dec 2025; historical index, not company sales. Fixed origin Dec 2024.

## 2. Get your data before analysis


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




Follow [exact download and access guide](data/DOWNLOAD_GUIDE.md) and [data access verification](data/ACCESS_VERIFICATION.md). Open approved files, inspect five source rows/cells, record provenance and source fields, then start analysis. Do not use an unapproved substitute. 

## 3. Business questions
Q1. Which baseline has lower 2025 MAE and what is the gap?

Q2. Which method has lower MAPE and absolute bias; does bias imply systematic over/under-forecast?

Q3. Which three months have greatest chosen-method absolute error?

Q4. What seasonal pattern can planners observe in historical monthly volume?

Q5. Which baseline and review alert should the planning team use, and why?

## 4. How to complete it
1. Sort YYYY-MM; add year/month number to Excel. Create forecast A by XLOOKUP 2024 equivalent month or exact year/month lookup, B by averaging the three 2022–24 same-month values. Lock formula references to training data.
2. Create error columns =forecast-actual and ABS(error); APE=ABS(error/actual)*100. For each forecast use AVERAGE on its 12 absolute, percentage and signed errors.
3. Plot actual 2025 and both forecasts; do not fit or adjust on 2025; January–December error rank from chosen method.

Illustrative example (fictional numbers): Actual 100 and forecast 104 gives signed error +4, absolute error 4, APE 4%; positive bias means overforecast.

Tools: Excel/Power Query, Python or SQL; one reproducible approach is sufficient. Power BI optional. [Detailed analysis/output specification](project/ANALYSIS_SPECIFICATION.md) and [local build guide](project/LOCAL_BUILD_GUIDE.md).

## 5. Deliverables
| ID | Required files | Specific acceptance evidence |
|---|---|---|
| D1 | `docs/01-discovery/requirements.md`, `data/metadata/SOURCE_MANIFEST.md`, `data/source_manifest.csv` | Stakeholder, decision, Q1–Q5, scope/field mapping; filenames, source/version, retrieval date, size/hash, row counts, five source checks and licence/portal access. |
| D2 | Editable `analysis/analysis.xlsx`, `analysis/analysis.ipynb` or `analysis/analysis.sql`; `data/processed/clean_data.csv`; `docs/02-implementation/method_log.md` | Reproducible from approved source, grain one calendar month; all filters/formulas/exclusion logic documented. |
| D3 | `outputs/summary.csv`, `outputs/forecast_scorecard.csv`, `outputs/error_priority.csv`, `outputs/data_quality.csv`, `outputs/quality_log.csv`, `outputs/report.pdf` or `outputs/report.md` | Exactly specified headers/rows and all five questions answered quantitatively. Three required visuals (below) and source/period/units/denominators labelled. |
| D4 | `docs/03-validation/test_results.csv`, `docs/03-validation/source_spot_checks.csv` | T1–T5 expected, actual, evidence, pass/fail/blocked and disposition; ≥5 independent checks, no unresolved material issue. |
| D5 | `docs/04-handover/recommendation.md` | Apply stated prioritisation rule; actual value, comparator, linked evidence, owner, next step, due date or timeframe, follow-up metric and limitation for each proposed review. |
| D6 | `submission/FINAL_SUBMISSION.md`, `CONTRIBUTIONS.md` | Assigned delivery repository under Mettelo, exact final commit SHA/tag, artifact links, source/AI disclosure and repeatability instructions. |

### Exact CSV outputs

| Path | Columns in order | Grain/required coverage |
|---|---|---|
| `data/processed/clean_data.csv` | `month,volume_index` | one calendar month |
| `outputs/summary.csv` | `month,actual,seasonal_naive,three_year_seasonal_mean,error_naive,error_mean,absolute_error_naive,absolute_error_mean` | 12 holdout months |
| `outputs/forecast_scorecard.csv` | `method,test_months,mae,mape_pct,mean_signed_error,max_absolute_error,selected` | Exactly two rows, 12 test months each. |
| `outputs/error_priority.csv` | `month,selected_method,actual,forecast,signed_error,absolute_error,rank,investigation_question` | Top three absolute errors, ties earlier month. |
| `outputs/data_quality.csv` | `check_id,input_count,retained_count,excluded_count,missing_count,reason,unit` | One row per meaningful filter or quality check; don't add overlapping counts. |
| `outputs/quality_log.csv` | `check_id,issue,affected_rows,action,evidence` | One row per material issue or empty header if none. |
| `docs/03-validation/source_spot_checks.csv` | `check_id,source_file,source_locator,metric,expected,actual,status,evidence` | At least five independent checks. |

Use blank CSV cells for not available, not zero. Record units: percentages as proportions unless header says pct/pp; `*_pp` is percentage-point number, `*_pct` is percentage number. Do not round before calculation; display in suitable units, with rounding noted.

### Decision pack
- One-page decision summary, followed by methods, data quality and limitations (2–4 pages total or equivalent Markdown).
- Chart 1: Monthly retail index 2017–2025 (mark cutoff Dec 2024).
- Chart 2: Actual 2025 vs forecast A/B (index points).
- Chart 3: Monthly absolute errors for both methods.
- Each conclusion links to a relevant table/chart and numerical result, with scope/denominator.
- Provide editable source, not screenshot-only. Supporting tables must be exports of the analysis or traceable calculations.

## 6. Acceptance criteria
- T1: 108 unique consecutive months, Jan 2017–Dec 2025; all positive; 96 training/context months and 12 holdout rows.
- T2: Each 2025 baseline uses same-month 2024 or mean 2022–2024; trace exact inputs for five holdout months, never 2025.
- T3: Signed error forecast−actual; MAE mean absolute error, MAPE mean abs(error/actual)×100, bias mean signed error; recompute scorecard to 0.01 index points/pp.
- T4: 2 scorecard rows, 12 test records per method, selected by documented rule; compare all 12 actual/forecast values.
- T5: Top 3 error months exactly match order, report labels index not revenue; fixed retrospective/revised-data limitation recorded.

Use [full acceptance criteria](project/ACCEPTANCE_CRITERIA.md), [assessment rubric](project/ASSESSMENT_RUBRIC.md) and validation log. Data ready, all D1–D6, correct checks, traceability and own Mettelo delivery repository are mandatory. Material errors block sign-off.

## 7. Submit your work
Create/use your assigned **private repository under the Mettelo GitHub organisation** (recommended naming pattern `MTL-SOLO-DA-093-<github-username>`, unless assigned another name). Never commit your solution to this master challenge. Accept invitation, select owner Mettelo, upload authored files, commit and tag `v1.0-mettelo-submission`. If organisation permission is missing, request provisioning. Submit exact URL, tag and final SHA using the designated Mettelo submission channel. Full [submission guide](submission/SUBMISSION_GUIDE.md) and [final submission template](submission/FINAL_SUBMISSION.md).

## 8. Project navigation
[Getting started](project/GETTING_STARTED.md) · [Project brief](project/PROJECT_BRIEF.md) · [Data download](data/DOWNLOAD_GUIDE.md) · [Analysis specification](project/ANALYSIS_SPECIFICATION.md) · [Deliverables](project/DELIVERABLES.md) · [Acceptance](project/ACCEPTANCE_CRITERIA.md) · [Submission](submission/SUBMISSION_GUIDE.md)
