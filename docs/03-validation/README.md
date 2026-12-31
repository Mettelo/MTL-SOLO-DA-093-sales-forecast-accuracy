# Validation

Complete test_results.csv and add five manual source spot checks with source row, calculation, expected and actual. Record all issues in outputs/quality_log.csv.

T1 — 108 distinct contiguous months; 12 test rows.

T2 — Every forecast uses only values observed through Dec 2024; no test leakage.

T3 — All actual values positive; MAPE denominator actual.

T4 — Recalculate at least five errors; metric summary agrees with detail.

T5 — Plot actual vs forecasts and document retrospective revised-data limitation.
