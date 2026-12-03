# HR KPI Excel Dashboard

An interactive HR analytics dashboard built entirely in Microsoft Excel. It tracking core workforce metrics for a company of 200 employee records, using PivotTables, PivotCharts, and slicers.

## Dahsboard preview

![Dashboard Preview](Dashboard/dashboard_preview.png)

## Overview

I built a single-page dashboard the way an HR or People Ops team would use it day to day. Pick a department with the slicer, and the KPIs and charts update. No one has to touch the raw data to get answers.

## Key Insights

- Attrition of 22% means roughly 1 in 5 employees has left.
- Enginnering earns about $28k more on average than Customer Support.
- 90% of active employees are rated 3 or 4, so very few are at the extremes.

## KPIs tracked

- **Total Headcount** — 156 active employees
- **Attrition Rate** — 22.0%
- **Average Tenure** — 5.8 years
- **Gender Split** — 50.6% female / 49.4% male
- **Average Salary by Department** — ranges from $44.3K (Customer Support) to $72.1K (Engineering), across 7 departments
- **Performance Rating Distribution** — ratings 1–5, with the bulk of employees rated 3 (77) and 4 (63)

## Tools & skills used

- PivotTables & PivotCharts
- COUNTIFS / AVERAGEIFS formulas
- Excel Tables (structured references)
- Slicers for interactive filtering by department
- Dashboard layout and formatting, built for a single-screen view

## How to explore it

1. Open `Excel/hr_employee_data.xlsx` in Microsoft Excel (desktop version recommended for slicers)
2. Go to the **Dashboard** sheet and click the department slicer to filter the charts
3. Check the **Raw Data** sheet to see the records behind the dashboard


## Data

Synthetic dataset of 200 employee records, department, job title, salary, hire/termination dates, and performance ratings. Built to be realistic enough to demonstrate real HR reporting questions, not pulled from any real company.


## Repository Structure

```

hr-kpi-excel-dashboard/
├── Dashboard/         
│   └── dashboard_preview.png
|         
├── Excel/
│   └── hr_employee_data.xlsx
|
├── pyproject.toml
|
└── README.md

```

## Author

SALAHDDINE DKAKI --> [LinkedIn](https://www.linkedin.com/in/salahddinedkaki/) | [GitHub]([github.com/SALAHDDINEDKAKI](https://github.com/SALAHDDINEDKAKI)).
