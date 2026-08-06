# Sales Overview Dashboard

An interactive Power BI dashboard that tracks business performance and key sales metrics in real time — built on the Superstore retail dataset.

![Dashboard Overview](assets/dashboard-overview.png)

## Overview

This dashboard gives a complete view of sales performance across time, geography, categories, and products, helping identify trends, top performers, and the impact of discounting on profitability.

## Key Metrics (KPI Cards)

| Metric | Value |
|---|---|
| Total Sales | 2.30M |
| Total Profit | 286.40K |
| Total Orders | 5K |
| Profit Margin | 12.47% |

## Features

- **Total Sales by Month** — an area/line chart tracking monthly sales trends across the year, highlighting seasonal peaks and dips.
- **Total Sales by State** — a geographic map visualizing sales concentration across regions, with bubble size representing sales volume.
- **Total Sales by Sub-Category** — a horizontal bar chart ranking sub-categories (Phones, Chairs, Storage, Copiers, etc.) by total sales.
- **Product-Level Performance Table** — a detailed breakdown of Total Sales, Total Profit, and Quantity Sold for individual products, with running totals.
- **Discount Impact on Profitability** — a bubble chart correlating average discount percentage against total profit per product, revealing how heavy discounting erodes margins.
- **Dynamic Filters** — slicers for Year (2011–2015), Region (Central, East, South, West), and Category (Furniture, Office Supplies, Technology) allow drill-down into any segment.

## Insights Surfaced

- Sales show strong seasonal growth toward the end of the year.
- Phones and Chairs are the top-performing sub-categories by revenue.
- Several products (e.g., Cisco TelePresence System, GBC DocuBind P400) generate negative profit despite solid sales — a sign of excessive discounting.
- Higher discount rates generally correlate with declining or negative profit, most visible past the ~0.4 discount mark.

## Tools & Skills Used

- **Power BI** — data modeling, DAX measures, interactive visuals, and slicers
- **Data Visualization** — KPI cards, maps, bar charts, tables, bubble/scatter charts
- **Business Analysis** — profitability analysis, discount impact analysis, regional performance tracking

## Files

- `Sales-Overview-Dashboard.pbix` — the Power BI project file
- `assets/` — dashboard screenshots

## Author

**Anupam Bhowmick**
[LinkedIn](https://www.linkedin.com/in/anupam-b-12261b3a4) · [GitHub](https://github.com/anupam-del)
