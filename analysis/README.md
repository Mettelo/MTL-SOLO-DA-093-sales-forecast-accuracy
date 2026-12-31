# Analysis workspace

Create analysis.xlsx, analysis.ipynb or analysis.sql here; include instructions to reproduce all outputs. Follow [local build guide](../project/LOCAL_BUILD_GUIDE.md).

1. Check 108 consecutive months, sort dates and plot historical seasonality.
2. Use 2017–2024 for context/training and lock 2025 as unseen test; forecast each 2025 month from the matching 2024 month (A) and average matching months 2022–2024 (B).
3. For each test month compute predicted minus actual, absolute error and absolute percentage error; calculate MAE, MAPE and mean signed bias by method.
4. Compare monthly errors, total MAE and bias; take lowest MAE unless business trade-off is documented. Do not tune on 2025.
5. Recommend selected method and three months to investigate, with practical threshold based on historical errors.
