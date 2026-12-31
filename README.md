# Retail Sales Forecast Accuracy

**Project:** MTL-SOLO-DA-093 · **Solo project**  
**Career focus:** Commercial analyst / demand planning analyst · **Stakeholder:** Demand Planning Manager

## Business context and problem statement

A retail planning team needs a simple forecasting baseline for monthly volume planning. Recent decisions have been informed by the previous year's sales pattern, but the manager does not know whether a single previous year is more reliable than a longer seasonal average. A forecast that looks accurate in historical fitting may not work on unseen months.

## Your assignment

Compare two seasonal forecasting baselines on the same unseen 2025 period. Recommend the more defensible baseline and identify the months where forecast error requires further planning investigation.

**Scope:** ONS Great Britain all-retailers volume index, including fuel, series J5DD, non-seasonally adjusted, January 2017–December 2025. Use January 2025–December 2025 as holdout; no 2025 values may enter either forecast. The series is an index, not store revenue or unit sales.

## Data and resources

**Data availability:** The fixed input is included in this repository; no additional dataset is required.

**How to download:** Open the included fixed file and click GitHub's **Download raw file** button (or choose **Raw**, then save the CSV). No external download is required.

| File | Access |
|---|---|
| `j5dd_2017_2025.csv` | [Included dataset](data/raw/j5dd_2017_2025.csv) · [ONS original CSV](https://www.ons.gov.uk/generator?format=csv&uri=%2Fbusinessindustryandtrade%2Fretailindustry%2Ftimeseries%2Fj5dd%2Fdrsi) |

The fixed source extract is already included: [j5dd_2017_2025.csv](data/raw/j5dd_2017_2025.csv). Download is unnecessary. Columns: `month` and `volume_index`. The alternative publisher download includes other period labels and may be revised; use the supplied extract to keep results comparable.

**Publisher:** [Source and documentation](https://www.ons.gov.uk/businessindustryandtrade/retailindustry/timeseries/j5dd/drsi) · **Alternative access:** [Publisher or documented alternative](https://www.ons.gov.uk/businessindustryandtrade/retailindustry/datasets/retailsales). [Detailed download guide](data/DOWNLOAD_GUIDE.md) · [Source/access status](data/ACCESS_VERIFICATION.md).

**Attribution and handling:** ONS, Open Government Licence v3.0. Contains public sector information licensed under the OGL v3.0. https://www.nationalarchives.gov.uk/doc/open-government-licence/version/3/ Keep restricted or large original inputs outside the delivery repository; provide source links or an approved accessible data path instead.

## Analytical requirements

Your approach is your decision. Your work must address the following questions and evidence requirements:

1. Assess seasonal and year-to-year volume patterns in the 2017–2024 history.
2. Produce twelve monthly predictions for each baseline at a December 2024 forecast origin: previous year's same month, and mean of the same month in 2022–2024.
3. Compare actuals with predictions using MAE, MAPE and mean signed error (forecast minus actual). Identify systematic over-/under-forecasting and the three largest absolute-error months for the selected method.
4. Recommend one baseline using holdout MAE as the primary measure, explain any trade-off, and propose a practical forecast-monitoring trigger.

## Tools and approach

You may use any suitable analytical or reporting tools, including Excel, Power BI, Tableau, SQL, Python, R, Google Sheets, or a combination. A dashboard is not mandatory if an analytical report communicates the required evidence clearly. No specific language, software licence, dashboard layout or file format is prescribed. The submitted analytical work must be editable or reproducible with the chosen tools; a screenshot alone is not sufficient.

## Expected deliverables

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

## Acceptance criteria

The project is complete when all three outcomes are present and the following evidence can be reviewed:

- The fixed extract contains 108 consecutive months and 12 holdout observations; both methods use pre-2025 information only.
- The two methods are implemented as specified and scored over identical months; errors and scorecard values can be recalculated from the monthly evidence.
- The recommendation follows holdout performance, acknowledges bias or ties and identifies the three largest absolute errors correctly.
- The result is labelled as a retail volume index; retrospective performance is not presented as a guaranteed future forecast.
- The chosen approach is reproducible or auditable from accessible working files and sources; key figures in the decision product match the analysis. Record representative independent source checks and material limitations in a location the reviewer can identify.
- The submission is accessible to authorised Mettelo reviewers, and no unauthorised personal/restricted material or fabricated result is included.

## How to submit

1. Accept the Mettelo GitHub organisation invitation. Open your assigned delivery repository under [Mettelo](https://github.com/orgs/Mettelo/repositories), or create a **private repository owned by Mettelo** if you have permission. Recommended name: `MTL-SOLO-DA-093-<github-username>`. Use the assigned name if provided. If you cannot select Mettelo as owner, request provisioning rather than using a personal namespace.
2. Complete the analysis in your delivery repository, not in this master challenge. Organise your work so a reviewer can locate the three deliverables, source references, calculations and evidence. The provided folders and CSV headers are optional starting points, not a requirement to create separate files for every check.
3. Include a clear README in your delivery repository with the problem, tools used, source and version/access details, how to reproduce or inspect the analysis, links to the three deliverables, and any limitations or external/AI assistance. Commit your authored work; do not commit restricted or personal source data. Tag the final commit `v1.0-mettelo-submission`.
4. Submit the repository URL, tag and final commit SHA through the designated Mettelo submission channel; ensure Mettelo reviewers can access all necessary materials. See [submission guide](submission/SUBMISSION_GUIDE.md).

---

[Project brief](project/PROJECT_BRIEF.md) · [Deliverables](project/DELIVERABLES.md) · [Assessment rubric](project/ASSESSMENT_RUBRIC.md) · [Data access](data/DOWNLOAD_GUIDE.md) · [Submission guide](submission/SUBMISSION_GUIDE.md)
