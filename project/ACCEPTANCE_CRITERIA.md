# Acceptance criteria — Retail Sales Forecast Accuracy

## Data readiness (mandatory)
Open every approved input and inspect ≥5 rows/cells; confirm exact schema, period and grain, correct source and reuse terms, source size/hash, download date, row counts and scope. Save evidence in D1. If download fails, use documented equivalent route or obtain Mettelo approval; no made-up rows or alternate dataset. Pending source packs must not be marked ready.

## Scenario-specific validation

| Test | Pass condition | Evidence |
|---|---|---|
| T1 | 108 unique consecutive months, Jan 2017–Dec 2025; all positive; 96 training/context months and 12 holdout rows. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T2 | Each 2025 baseline uses same-month 2024 or mean 2022–2024; trace exact inputs for five holdout months, never 2025. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T3 | Signed error forecast−actual; MAE mean absolute error, MAPE mean abs(error/actual)×100, bias mean signed error; recompute scorecard to 0.01 index points/pp. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T4 | 2 scorecard rows, 12 test records per method, selected by documented rule; compare all 12 actual/forecast values. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |
| T5 | Top 3 error months exactly match order, report labels index not revenue; fixed retrospective/revised-data limitation recorded. | Record actual count/value and source or output row/formula; status PASS/FAIL/BLOCKED. |

## Sign-off gates
| Gate | Pass condition |
|---|---|
| A1 | D1 actual approved data opened and provenance complete; Q1–Q5 and scope recorded. |
| A2 | D2 same results when rerun from approved inputs; correct grain, filters, missing values and exclusions; no hidden manual steps. |
| A3 | D3 CSV header/order, row coverage and calculations meet [deliverables](DELIVERABLES.md), including `outputs/forecast_scorecard.csv`, `outputs/error_priority.csv`; report quantitatively answers all Q1–Q5. |
| A4 | All three charts labelled with units, dates, cohort and source; figures trace to summary; T1–T5 executed, five source checks recorded; no unresolved material discrepancy. |
| A5 | D5 follows the decision rule below with evidence, comparator, practical owner/timeframe/KPI and limitations. |
| A6 | D6 repository is the participant's assigned delivery repository under Mettelo, reviewer has access; tag and SHA match, contributions/attribution complete; no prohibited data committed. |

## Decision rule
Select the method with lower 2025 MAE (tie within 0.01 index points: lower absolute bias, then seasonal naive). Identify three largest absolute-error months for the selected model. Propose a monthly review alert using a transparent threshold from the selected model's retrospective error (e.g., its 2025 MAE), explicitly not a validated future threshold.

Material gate or test failure blocks sign-off. Unknown, unavailable, suppressed or excluded values must be stated; a BLOCKED test is not a pass. No marks for fictional findings.