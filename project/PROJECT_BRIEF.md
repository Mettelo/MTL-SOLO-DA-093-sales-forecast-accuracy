# Retail Sales Forecast Accuracy — Project brief

**Project:** MTL-SOLO-DA-093 · **Stakeholder:** Demand Planning Manager · **Role:** Commercial analyst / demand planning analyst

## Business context
A retail planning team needs a simple forecasting baseline for monthly volume planning. Recent decisions have been informed by the previous year's sales pattern, but the manager does not know whether a single previous year is more reliable than a longer seasonal average. A forecast that looks accurate in historical fitting may not work on unseen months.

## Assignment
Compare two seasonal forecasting baselines on the same unseen 2025 period. Recommend the more defensible baseline and identify the months where forecast error requires further planning investigation.

## Scope
ONS Great Britain all-retailers volume index, including fuel, series J5DD, non-seasonally adjusted, January 2017–December 2025. Use January 2025–December 2025 as holdout; no 2025 values may enter either forecast. The series is an index, not store revenue or unit sales.

## Analytical requirements
1. Assess seasonal and year-to-year volume patterns in the 2017–2024 history.
2. Produce twelve monthly predictions for each baseline at a December 2024 forecast origin: previous year's same month, and mean of the same month in 2022–2024.
3. Compare actuals with predictions using MAE, MAPE and mean signed error (forecast minus actual). Identify systematic over-/under-forecasting and the three largest absolute-error months for the selected method.
4. Recommend one baseline using holdout MAE as the primary measure, explain any trade-off, and propose a practical forecast-monitoring trigger.

See [data access](../data/DOWNLOAD_GUIDE.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [submission guide](../submission/SUBMISSION_GUIDE.md).
