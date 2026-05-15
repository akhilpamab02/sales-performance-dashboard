# Sales Performance & Revenue Forecasting

SQL + Power BI project. Worked with 2 years of simulated retail sales data across 5 product lines — sales, returns, inventory, and customer records.

## What I built

**SQL layer:** Aggregated raw transactional data using CTEs and window functions. Calculated running totals, period-over-period comparisons, and SKU-level performance metrics.

**Power BI dashboard:** 10-page report with drill-through by region, channel, and time period. Added custom DAX measures for margins and YoY growth. Found $2M+ in underperforming SKUs that weren’t surfacing in the existing Excel reports.

**Forecast:** Time-series trend analysis for 6-month revenue forecast. Validated against a holdout period — 93% accuracy.

## Files

- `sales_analysis_queries.sql` — main SQL queries (aggregations, window functions, SKU analysis)
- `revenue_forecast.py` — time-series forecasting with trend decomposition
- `dax_measures.txt` — Power BI DAX measures reference

## Notes

The SKU underperformance finding came from comparing sell-through rate vs margin — some high-revenue SKUs were actually dragging overall margin down significantly. Wouldn’t have caught it without the drill-through filter setup.