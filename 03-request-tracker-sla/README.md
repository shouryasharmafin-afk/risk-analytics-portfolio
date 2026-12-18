# Request Tracker with SLA Monitoring

![Request Tracker dashboard](dashboard.png)

**Data:** 400 synthetic requests raised between 3 Aug and 26 Oct 2026 (on-boarding, off-boarding, access changes, documentation updates and ad hoc requests), handled by 6 analysts. The source file is `requests_data.csv`.

**Files**
- `Request_Tracker_SLA.xlsx`: tracker with formulas for status, due date (WORKDAY), overdue flag and SLA result; data checks; 12 validation test cases; summary; dashboard; findings and recommendations; Power BI guide.
- `Request_Tracker_SLA.pbix`: Power BI version with 8 DAX measures. Page 1 is the dashboard (a KPI card, 4 charts, 3 slicers and an analyst table); page 2 is the check page with the seven figures reconciled to Excel. It loads only valid records. The file path in Power Query points to a local folder, so change the source to your copy of `requests_data.csv` to refresh it.
- `requests_data.csv`: the raw synthetic data, 400 rows and 17 columns.
- `dax_measures.md`: the DAX measures used in the dashboard.
- `dashboard.png`: screenshot of the Power BI dashboard.

**What it does:** flags duplicates and missing values (400 rows to 390 valid), tests the SLA logic on 12 hand-checked cases (all pass), and reports SLA compliance by priority and request type.

**Result:** SLA compliance is 81.9% against a 90% target (307 met, 68 breached) and 9 of the 24 open requests are overdue. High priority is weakest at 70.4% and Offboarding is the weakest request type at 74.7%.

**Checks:** seven Power BI figures were reconciled to Excel (total, open, overdue, met, breached, compliance rate, average days) and all 7 match; the two rates are compared at the 2 decimals shown on the Power BI card.

**Recommendations:** triage High-priority requests first; add a checklist or automatic trigger for Offboarding; review overdue open requests daily and make key fields mandatory at intake.

**Limits:** synthetic data, no public holidays, one SLA clock per request, as-of date fixed at 28 Oct 2026.
