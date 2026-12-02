# Construction-Analytics-Dashboard

## Project Overview

This project is a five-page interactive Power BI report developed for the Week 4 Virtual Construction Business Intelligence assignment. It uses project and task data from six construction projects covering May–October 2026.

The report lets managers start with a portfolio overview, then investigate progress, workload, spending, and issue resolution by project, work stage, month, or other relevant filters.

## Business Objectives

- **Project oversight:** Monitor project status, geographic distribution, approved budgets, and cost differences across the portfolio.
- **Workflow efficiency:** Compare reported progress across projects and stages, then identify areas that need follow-up.
- **Resource management:** Compare planned and actual hours, and identify where recorded rework is concentrated.
- **Cost control:** Compare monthly spending with the task cost plan and rank projects by both rupee variance and percentage overrun.
- **Issue resolution:** Compare issues found and resolved, and identify stages with the largest resolution gaps.

## Key Performance Indicators

The values below represent the full portfolio with all slicers cleared.

| KPI | Result |
|---|---:|
| Total projects | 6 |
| Project status | 5 active, 1 completed |
| Work stages | 5 |
| Average reported progress | 79.6% |
| Approved project budget | ₹839.00 lakh |
| Planned task cost | ₹836.28 lakh |
| Actual task cost | ₹881.31 lakh |
| Task cost variance | +₹45.03 lakh |
| Planned hours | 21,586 |
| Actual hours | 22,547 |
| Rework hours | 631 |
| Issues found | 2,949 |
| Issues resolved | 2,481 |
| Issue fix rate | 84.1% |

## Tech Stack and Data Model

- **Power BI Desktop:** Report design, interactive slicers, KPI cards, charts, a filled map, and matrices.
- **Power Query:** Data preparation, including column types and month formatting.
- **DAX:** Measures for progress, hours variance, cost variance, percentage overrun, and issue fix rate.
- **Data source:** `Virtual_Construction_5Page_DataModel.xlsx`.

| Table | Contents |
|---|---|
| `Projects` | Six project records with project ID, name, region, sector, status, approved budget, and coordinator. |
| `Construction_Tasks` | 180 project–stage–month records containing progress, planned and actual hours, rework, task costs, and issue counts. |

The tables have a one-to-many relationship through `Project_ID`. Project attributes filter the related task records. The approved budget is calculated at project level, while planned and actual task costs are calculated from task records.

## Dashboard Pages

| Page | Main visuals | Business use |
|---|---|---|
| **1. Project Overview** | KPI cards, progress gauge, cost variance bars, state map, and project status donut | Review portfolio health and identify projects with the largest cost differences. |
| **2. Workflow & Stage Progress** | Stage comparison, monthly trend, project ranking, and project-by-stage matrix | Identify which project and stage combinations need a closer review. |
| **3. Team Hours & Workload** | Planned vs actual hours by stage, rework by coordinator, monthly rework trend, and project hours variance | Find where effort exceeded plan and where rework is concentrated. |
| **4. Cost & Budget Tracking** | Monthly cost combo chart, sector spending donut, project reconciliation table, and overrun percentage ranking | Compare spending with plan and investigate project cost differences. |
| **5. Issue & Clash Resolution** | Issues found vs resolved, stage gap ranking, monthly fix rate, and project-by-stage matrix | Identify where coordination teams should review issue resolution. |

## Dashboard Features and Interactivity

- **Page-specific slicers:** Use Date and Project throughout the report. Additional filters include Region, Status, Work Stage, Sector, and Coordinator, depending on the page.
- **Portfolio-to-detail analysis:** Use the report tabs to move from a headline KPI to the charts and tables that explain it. Apply the same project and date selections when comparing figures across pages.
- **Visual tooltips:** Hover over data points to inspect their values. On the state map, hover over a shaded state to review its project count.
- **Planned enhancements:** The design report describes a date-range slider, timeline drill-down, and project drillthrough as future additions.

**Example:** Select a project on the Cost & Budget Tracking page to compare its monthly planned and actual costs. Apply the same project and date filters on Team Hours & Workload to check whether recorded hours also exceeded plan during that period.

## Key Insights

- **Progress:** Average reported progress dipped to **75.4% in August** and rose to **81.7% in September**. The project-by-stage matrix helps teams investigate the results behind those monthly averages.
- **Workload:** Actual effort exceeded planned effort by **961 hours**. September recorded the highest monthly rework at **145 hours**.
- **Costs:** Actual task costs exceeded the plan by **₹45.03 lakh**, or approximately **5.4%**. GreenValley Digital Twin Campus had the highest percentage overrun at **7.2%**.
- **Issue resolution:** The portfolio resolved **2,481 of 2,949** reported issues, giving an **84.1%** fix rate. **5D Cost Takeoff** had the largest period resolution gap at **103**.

## How to Open the Dashboard

1. Download the `.pbix` file from this repository.
2. Open it in **Power BI Desktop**.
3. Start on **Project Overview** and use the page tabs to explore the five views.
4. Use the slicers to investigate a specific project or period. Clear the selections to return to the full portfolio.

## Conclusion

The dashboard gives construction managers a consistent way to review progress, effort, spending, and issue resolution. They can use portfolio trends and rankings to decide where to investigate, then use the detailed charts and tables to guide follow-up. Schedule adherence, equipment utilization, and open issue backlog would require additional baseline, capacity, and issue-level data.
