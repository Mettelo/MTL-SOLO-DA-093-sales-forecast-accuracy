# Project brief — Retail Sales Forecast Accuracy

## Commission and problem
**Your role:** Retail · commercial planning analyst. You are the solo analyst reporting to the **Demand Planning Manager** in a simulated commission using authentic published data.

Demand planners need one simple, reproducible baseline for monthly Great Britain retail volume planning. They cannot choose on a fitted trend: the decision is which baseline delivers lower out-of-sample error in 2025 and which months warrant contingency review, using a fixed retrospective ONS release.

## Decision and outcome
Select the method with lower 2025 MAE (tie within 0.01 index points: lower absolute bias, then seasonal naive). Identify three largest absolute-error months for the selected model. Propose a monthly review alert using a transparent threshold from the selected model's retrospective error (e.g., its 2025 MAE), explicitly not a validated future threshold.

## In scope
ONS Great Britain retail volume index J5DD, non-seasonally adjusted, all retailers including fuel, Jan 2017–Dec 2025; historical index, not company sales. Fixed origin Dec 2024.

Out of scope: work requiring team members, paid services or production infrastructure, unapproved data substitution, fabricated outcomes, and unsupported causal or individual-level conclusions. The dataset represents the specified published source, not a real engagement with its publisher.

## Required business questions
Q1. Which baseline has lower 2025 MAE and what is the gap?

Q2. Which method has lower MAPE and absolute bias; does bias imply systematic over/under-forecast?

Q3. Which three months have greatest chosen-method absolute error?

Q4. What seasonal pattern can planners observe in historical monthly volume?

Q5. Which baseline and review alert should the planning team use, and why?

## How to work
1. Sort YYYY-MM; add year/month number to Excel. Create forecast A by XLOOKUP 2024 equivalent month or exact year/month lookup, B by averaging the three 2022–24 same-month values. Lock formula references to training data.
2. Create error columns =forecast-actual and ABS(error); APE=ABS(error/actual)*100. For each forecast use AVERAGE on its 12 absolute, percentage and signed errors.
3. Plot actual 2025 and both forecasts; do not fit or adjust on 2025; January–December error rank from chosen method.

See [calculation and output specification](ANALYSIS_SPECIFICATION.md), [deliverables](DELIVERABLES.md), [acceptance criteria](ACCEPTANCE_CRITERIA.md) and [data download guide](../data/DOWNLOAD_GUIDE.md).
