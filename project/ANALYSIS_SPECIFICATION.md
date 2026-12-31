# Analysis specification — Retail Sales Forecast Accuracy

## Decision
Select the method with lower 2025 MAE (tie within 0.01 index points: lower absolute bias, then seasonal naive). Identify three largest absolute-error months for the selected model. Propose a monthly review alert using a transparent threshold from the selected model's retrospective error (e.g., its 2025 MAE), explicitly not a validated future threshold.

## Walkthrough
1. Sort YYYY-MM; add year/month number to Excel. Create forecast A by XLOOKUP 2024 equivalent month or exact year/month lookup, B by averaging the three 2022–24 same-month values. Lock formula references to training data.
2. Create error columns =forecast-actual and ABS(error); APE=ABS(error/actual)*100. For each forecast use AVERAGE on its 12 absolute, percentage and signed errors.
3. Plot actual 2025 and both forecasts; do not fit or adjust on 2025; January–December error rank from chosen method.

**Illustrative calculation (fictional):** Actual 100 and forecast 104 gives signed error +4, absolute error 4, APE 4%; positive bias means overforecast.

## Output contract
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

## Questions
Q1. Which baseline has lower 2025 MAE and what is the gap?

Q2. Which method has lower MAPE and absolute bias; does bias imply systematic over/under-forecast?

Q3. Which three months have greatest chosen-method absolute error?

Q4. What seasonal pattern can planners observe in historical monthly volume?

Q5. Which baseline and review alert should the planning team use, and why?

## Validation
See [acceptance criteria](ACCEPTANCE_CRITERIA.md).