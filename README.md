# Medicare Home Health: Annual Forecasting Prototype

An exploratory public-data project comparing annual Medicare home-health patient forecasts across states and territories, with a Power BI dashboard. No company data is used.

## Data
CMS Medicare Home Health Patients and Visits by State, 2017–2025. Annual files summarize patients, visits and reimbursement across states, territories and DC. The target is patients receiving care.

2025 catalog: https://catalog.data.gov/dataset/medicare-home-health-patients-and-visits-by-state-2025-01-01
The catalog marks the data public and links to the U.S. government works notice. Nine annual CSVs are included. The 2025 catalog lists a September 1, 2026 update; data may be revised.

## Method and validation
The notebook combines 55 areas per year (495 rows), normalizes area names and checks missing values and duplicate area-years. It compares last-year persistence with a pooled random forest using lagged counts and prior growth. Each 2023–2025 one-year-ahead backtest trains on earlier years only.

Across 165 held-out area-years, persistence WAPE was 6.15% and random forest WAPE was 6.68%. Yearly WAPE: 2023 11.26% vs 5.74%; 2024 4.69% vs 10.29%; 2025 2.70% vs 3.96% (persistence vs forest).

WAPE is total absolute error divided by total actual patients; it weights large areas more. These same holdouts were used to compare models, so results are not an independent final test or a guarantee for each area.

## Limitations
The 2026 values are illustrative scenarios using 2025 data, with persistence as a provisional baseline and no prediction interval. This is not a monthly company, referral, active-census, care-hours or staffing forecast. Verify source definitions and release timing before any use.

## Files and reproduction
Open the notebook in JupyterLab with Python, pandas, NumPy, scikit-learn and Matplotlib. Keep the nine cy-*.csv files beside it and run all cells in order. The notebook overwrites the generated actuals, backtest, metrics and 2026 scenario CSVs in this folder.

The PBIX report contains annual actuals and a 2026 scenario page. Open it in Power BI Desktop. Its imported snapshot is viewable, but refresh on another machine may require repointing its local CSV sources via Data source settings.

The PDF is a static two-page snapshot of the report. It shows only the visible table and slicer rows; use the PBIX or generated CSVs to explore all areas.