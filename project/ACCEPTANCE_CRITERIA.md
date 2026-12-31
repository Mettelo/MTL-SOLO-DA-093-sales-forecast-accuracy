# Acceptance criteria

## Functional tests
T1 — 108 distinct contiguous months; 12 test rows.

T2 — Every forecast uses only values observed through Dec 2024; no test leakage.

T3 — All actual values positive; MAPE denominator actual.

T4 — Recalculate at least five errors; metric summary agrees with detail.

T5 — Plot actual vs forecasts and document retrospective revised-data limitation.

## Definition of done
- AC1: D1 includes exact original source/versions and input fields; all scope decisions documented.
- AC2: D2 workflow can be rerun from the documented inputs; no manual hidden calculations.
- AC3: D3 answers Q1–Q5 numerically, includes intended three visuals and clean/summary schemas; no invented results.
- AC4: D4 records T1–T5 with expected/actual/status and five independently traced values; unresolved material defects block submission.
- AC5: D5 supports the commissioned decision: Select a baseline for planning and identify which months require contingency review. Actions include role, timeframe, KPI, evidence and caveat.
- AC6: D6 gives a working project link, attribution, rerun steps and actual limitation disclosure.

A failed check must be corrected or clearly justified; unavailable data is never marked as passed.
