# Executive Summary & Profitability Dashboard (Excel)

An interactive, dynamic sales and profitability dashboard built in **Microsoft Excel**. This project transforms raw European sales data into actionable business insights, allowing stakeholders to monitor financial health, revenue trends, and regional performance in real time.

## Dashboard Preview
![Executive Summary & Profitability Dashboard](da.png)

---

## Project Overview
Designed with a clean, executive-ready layout, this workbook separates raw data, analytical processing, and visual presentation—enabling effortless cross-filtering by product category, country, and quarter without digging through spreadsheets.

## Key Performance Indicators (KPIs)
* **Total Revenue:** $4,21,612
* **Total Gross Profit:** $1,94,203.62
* **Gross Profit Margin:** 46.06%
* **Total Units Sold:** 4,366
* **Total Orders:** 1,747
* **COGS (Cost of Goods Sold):** $2,27,407.96

## Visualizations & Insights
* **Monthly Revenue & Profit Trend:** Dual-line chart comparing monthly revenue against gross profit from January to December.
* **Revenue by Country:** Horizontal bar chart highlighting top-performing European markets (led by Germany, the UK, and France).
* **Revenue Share by Channel:** Pie chart breaking down sales distribution across Corporate, Marketplace, Online Store, and Retail Partners.
* **Region-Wise Composition:** Donut chart illustrating revenue share across Central, Northern, and Western Europe.
* **Country-Wise Map Chart:** Geographic heat map (Filled Map) visualizing revenue density across Europe.

## Tools, Technologies & Methods Used
* **Microsoft Excel:** Core platform for data modeling, analysis, and dashboard design.
* **Pivot Tables & Pivot Charts:** Built the analytical backend to aggregate, summarize, and dynamically power every chart on the dashboard.
* **Interactive Slicers & Report Connections:** Linked slicers (**Product Category**, **Country**, and **Quarter**) across multiple Pivot Tables for seamless, one-click cross-filtering.
* **Dynamic KPI Cards:** Linked summary shapes directly to Pivot Table outputs so all metrics recalculate automatically when filters change.
* **Geographic Mapping:** Utilized Excel's **Filled Map Chart** (powered by Bing Maps) for spatial revenue visualization.
* **Sheet Navigation & UX Design:** Added custom hyperlink navigation buttons (`All PivotTables` and `Sales Data`) and structured the workbook cleanly into **Data**, **Pivot Tables**, and **Dashboard** layers.

## Workbook Structure
1. **`Dashboard`:** Main visual presentation layer featuring KPI cards, charts, slicers, and navigation buttons.
2. **`Pivot Tables`:** Backend analytical engine powering all charts and dynamic metrics.
3. **`Data`:** Cleaned and structured raw sales dataset.

## How to Use
1. Download the `.xlsx` file from this repository.
2. Open it in Microsoft Excel (desktop version recommended for full slicer and map chart support).
3. Use the slicers on the right side of the `Dashboard` tab to filter the view by **Product Category**, **Country**, or **Quarter** (Q1–Q4).
4. Use the top-right navigation buttons (`All PivotTables` / `Sales Data`) to inspect the underlying tables and raw data.
