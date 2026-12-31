# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Check 108 consecutive months, sort dates and plot historical seasonality.
2. Use 2017–2024 for context/training and lock 2025 as unseen test; forecast each 2025 month from the matching 2024 month (A) and average matching months 2022–2024 (B).
3. For each test month compute predicted minus actual, absolute error and absolute percentage error; calculate MAE, MAPE and mean signed bias by method.
4. Compare monthly errors, total MAE and bias; take lowest MAE unless business trade-off is documented. Do not tune on 2025.
5. Recommend selected method and three months to investigate, with practical threshold based on historical errors.



**Expected cleaned grain:** one calendar month. **Columns:** `month,volume_index`. Save to `data/processed/clean_data.csv`.

**Output columns:** `month,actual,seasonal_naive,three_year_seasonal_mean,error_naive,error_mean,absolute_error_naive,absolute_error_mean`. Save to `outputs/summary.csv`.

**Worked example — not source data:** Actual 100 and forecast 104 gives signed error +4, absolute error 4, APE 4%; positive bias means overforecast.

Use source documentation for definitions. Do not quietly drop rows: record exclusions and reasons. Avoid putting raw external data into your public repository unless redistribution is permitted.
