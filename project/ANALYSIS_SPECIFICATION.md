# Analytical requirements — Retail Sales Forecast Accuracy

## Assignment
Compare two seasonal forecasting baselines on the same unseen 2025 period. Recommend the more defensible baseline and identify the months where forecast error requires further planning investigation.

## Scope
ONS Great Britain all-retailers volume index, including fuel, series J5DD, non-seasonally adjusted, January 2017–December 2025. Use January 2025–December 2025 as holdout; no 2025 values may enter either forecast. The series is an index, not store revenue or unit sales.

## Requirements
1. Assess seasonal and year-to-year volume patterns in the 2017–2024 history.
2. Produce twelve monthly predictions for each baseline at a December 2024 forecast origin: previous year's same month, and mean of the same month in 2022–2024.
3. Compare actuals with predictions using MAE, MAPE and mean signed error (forecast minus actual). Identify systematic over-/under-forecasting and the three largest absolute-error months for the selected method.
4. Recommend one baseline using holdout MAE as the primary measure, explain any trade-off, and propose a practical forecast-monitoring trigger.

## Expected evidence
### Deliverable 1 — Forecast comparison and error analysis
- An editable forecasting analysis with 108 historical observations, a clear training/holdout split and a monthly comparison table for all 12 holdout months containing actual index, both forecasts, signed and absolute errors. Include a two-method scorecard with MAE, MAPE and mean signed error.
- Document the exact cutoff, data version and calculation logic so both forecasts can be reproduced.

Acceptable format: an editable workbook, SQL project, notebook/script, BI model, or equivalent working analysis with accessible supporting data or source references.

### Deliverable 2 — Forecast performance report
- A planning performance report or dashboard showing historical retail seasonality, 2025 actuals versus both forecast series, and the error pattern by month. Results must clearly show which baseline performed better and how material the difference was.
- Highlight the three greatest error months for the chosen baseline and any persistent bias.

Acceptable format: dashboard, analytical report or presentation, with supporting figures/tables and an accessible export or preview if the authoring platform requires a licence or login.

### Deliverable 3 — Forecast baseline and monitoring proposal
- A baseline selection and review plan stating the chosen method, quantitative comparison, three months for investigation, a proposed monitoring metric and alert threshold, and limits of applying a retrospective national index to future planning.

Acceptable format: concise action brief, written recommendations or a clearly labelled recommendation section within Deliverable 2. The three outcomes must be identifiable; they need not be three separate files.

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

The example headers in templates/ are optional structures. Preserve the analytical meaning and coverage of the deliverables, not a particular CSV header order.