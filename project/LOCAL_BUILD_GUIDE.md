# Local build guide

## Choose your workflow

- Excel: Data > Get Data > From Text/CSV, JSON or Workbook. For semicolon CSV set delimiter; for JSON expand list/record in Power Query. Save original data separately and add calculated columns/pivots on new sheets. LibreOffice works for CSV; use Python to flatten JSON if needed.
- Python: install Python 3, then optionally `python -m pip install pandas openpyxl matplotlib`. Place your notebook/script in analysis/ and use relative paths. Export CSV with headers and without row index. No cloud credential needed.
- SQL: import a clean CSV into a local engine (DuckDB/SQLite); retain import steps, SQL file and exported results.

## Exact project workflow
1. Sort YYYY-MM; add year/month number to Excel. Create forecast A by XLOOKUP 2024 equivalent month or exact year/month lookup, B by averaging the three 2022–24 same-month values. Lock formula references to training data.
2. Create error columns =forecast-actual and ABS(error); APE=ABS(error/actual)*100. For each forecast use AVERAGE on its 12 absolute, percentage and signed errors.
3. Plot actual 2025 and both forecasts; do not fit or adjust on 2025; January–December error rank from chosen method.

**Scope**: ONS Great Britain retail volume index J5DD, non-seasonally adjusted, all retailers including fuel, Jan 2017–Dec 2025; historical index, not company sales. Fixed origin Dec 2024.

**Illustrative calculation:** Actual 100 and forecast 104 gives signed error +4, absolute error 4, APE 4%; positive bias means overforecast.

**Output contract:** [analysis specification](ANALYSIS_SPECIFICATION.md) and [deliverables](DELIVERABLES.md). Export exact required CSVs, not just screenshots. Record excluded rows, preserve source and rerun workflow.