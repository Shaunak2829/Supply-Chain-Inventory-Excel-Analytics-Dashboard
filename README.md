# Supply-Chain-Inventory-Excel-Analytics-Dashboard

An end-to-end Excel analytics project analyzing supply chain performance and inventory health across carriers, routes, warehouses, and product categories. Built on a single Excel workbook using Power Query, Power Pivot, and DAX for data modeling and interactive dashboarding.

## Business Impact

**Supply Chain Management**
- Analyzed **$193.99M** in total revenue across carriers, routes, and time periods
- Identified a **66.03%** on-time delivery rate with **4.3 days** average delay — flagging a major service-level gap
- Benchmarked **13 carriers**; top performer (Schenker) generated **$25.98M**, while DHL, FedEx, and Local Courier logged the highest cumulative delays (450+ days each)
- Tracked **96.78%** fill rate and transit time by route (Sea, Rail, Road, Air, Same-day)

**Inventory Analysis**
- Managed **9.49M** units of total inventory with **1.76M** units shipped
- Measured **295.3 days** average supply — signaling excess stock in select categories
- Identified warehouse over-utilization risk in São Paulo (**112.74%**) and Seoul (**108.14%**)
- Compared reorder levels vs. current stock across 5 categories to highlight understock/overstock imbalances

## What This Project Demonstrates
- **Data Cleaning & Transformation:** Power Query for shaping raw transactional data
- **Data Modeling:** Power Pivot with relationships across fact/dimension tables
- **DAX:** Calculated measures for revenue, delays, fill rate, on-time %, and warehouse utilization
- **Dashboard Design:** Interactive slicers (Year, Month, Category, Region, Segment) with KPI cards, donut/pie charts, combo charts, and bar visualizations

## Tools Used
Excel · Power Query · Power Pivot · DAX · PivotTables & PivotCharts

## Dashboard Previews

| Supply Chain Management | Inventory Analysis |
|---|---|
| ![Supply Chain Dashboard](./screenshots/supply-chain-dashboard.png) | ![Inventory Dashboard](./screenshots/inventory-dashboard.png) |
