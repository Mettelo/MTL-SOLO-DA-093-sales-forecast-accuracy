# Tests

Run structural check with `python scripts/check_inputs.py` from repo root. It is not a substitute for analytical validation. Perform and record:

T1 — 108 distinct contiguous months; 12 test rows.

T2 — Every forecast uses only values observed through Dec 2024; no test leakage.

T3 — All actual values positive; MAPE denominator actual.

T4 — Recalculate at least five errors; metric summary agrees with detail.

T5 — Plot actual vs forecasts and document retrospective revised-data limitation.

Record five independent source spot checks and document any discrepancy before submission.