# linkedin-recruitment-analytics
# Recruitment Funnel Analytics (Python + SQL)

End-to-end hiring funnel analysis built to evaluate **sourcing channel ROI**, **cost-per-hire**, and **role-level bottlenecks** across 1,000 startup applications.

## Dashboard Preview
![Recruitment KPI Dashboard](recruitment_kpi_dashboard.png)

## Tech Stack
- **Python (Pandas, NumPy, Matplotlib):** Data generation, cleaning (whitespace normalization, datetime parsing, null flagging), and executive visualization.
- **SQL (SQLite):** Relational loading and KPI queries for Cost-per-Hire, Hire Rate %, and Funnel Velocity using `NULLIF`, aggregations, and sorting.

## Key Business Questions Answered
1. Which sourcing channels deliver the lowest cost-per-hire and fastest conversion?
2. Which startup roles experience the longest time in the hiring funnel?
3. How do Remote, Hybrid, and On-site modes compare in applicant volume and hire rate?

## Files
- `recruitment_analytics.ipynb` — Complete Python + SQL pipeline
- `raw_hiring_funnel.csv` — Raw 1,000-row dataset
- `cleaned_hiring_funnel.csv` — Cleaned dataset ready for SQL / Power BI
