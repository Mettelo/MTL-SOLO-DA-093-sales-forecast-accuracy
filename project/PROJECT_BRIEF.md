# Project brief — Retail Sales Forecast Accuracy

Commissioner: Demand Planning Manager. Planners need a dependable baseline for monthly retail volume planning. Two simple seasonal methods are competing; assess their out-of-sample accuracy before adopting either.

## Decision
Select a baseline for planning and identify which months require contingency review.

## Scope and boundaries
ONS Great Britain retail volume index J5DD, non-seasonally adjusted, all retailers including fuel, Jan 2017–Dec 2025; historical index, not company sales. Fixed origin Dec 2024.

## Requirements
Q1 — Which baseline has lower 2025 MAE?

Q2 — Which has lower MAPE and bias?

Q3 — Where are the largest errors?

Q4 — What seasonal pattern matters for planning?

Q5 — Which method and monitoring process should be adopted?

## Required method
1. Check 108 consecutive months, sort dates and plot historical seasonality.
2. Use 2017–2024 for context/training and lock 2025 as unseen test; forecast each 2025 month from the matching 2024 month (A) and average matching months 2022–2024 (B).
3. For each test month compute predicted minus actual, absolute error and absolute percentage error; calculate MAE, MAPE and mean signed bias by method.
4. Compare monthly errors, total MAE and bias; take lowest MAE unless business trade-off is documented. Do not tune on 2025.
5. Recommend selected method and three months to investigate, with practical threshold based on historical errors.

## Acceptance
See [criteria](ACCEPTANCE_CRITERIA.md) and [deliverables](DELIVERABLES.md).
