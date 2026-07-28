# Retail Analytics Dashboard (Power BI)

An end-to-end Power BI report that analyzes a retail/grocery business across three connected views: **sales & profit performance**, **product-level performance**, and **product returns**. Built to answer the questions a business owner actually asks — *Are we growing? What makes us money? And what's costing us?*

Covers **Jan 2025 – Apr 2026**, with ~**211M in net revenue** and ~**35M in profit** (17% margin).

---

## Report Pages

### 1. Sales & Profit Overview
![Sales & Profit](sales-profit.png)

The headline view of the business.
- **KPIs:** Total Net Revenue (211.59M), Total Profit (35.27M), Overall Profit Margin (17%)
- Monthly transaction volume, net revenue trend, and monthly profit breakdown
- Cumulative revenue growth (running total)
- Revenue share by year — 2025 (67%) vs 2026 (33%)
- Average transaction value trend
- Revenue vs. profit compared month by month
- Interactive month slicer

### 2. Product Performance
![Product Performance](products.png)

Where the money actually comes from, product by product.
- Revenue contribution treemap — **Cooking Oil 5L, Tea Pack 950g, and Basmati Rice 5kg** lead
- Top products by profit and by units sold
- Profit margin by product, plus a units-vs-margin scatter to spot high-volume/low-margin items
- Full product performance table (units, net revenue, profit, margin %)
- Interactive product slicer

**Insight:** high-revenue products aren't always high-margin — e.g. Cooking Oil 5L drives huge revenue at only ~12% margin, while items like Energy Drink and Biscuits sell less but margin near 30%.

### 3. Returns Analysis
![Returns](returns.png)

What's coming back and what it's costing.
- **KPIs:** Total Returns (~2K), Total Returned Value (~2M), Loss-Making Returns (15)
- Returns by category, by hour of day, and a day-of-week × hour heatmap
- Returned value by category (Grocery loses the most value)
- Payment method split — Cash 62%, Card 23%, Mobile Wallet 15%
- Daily returns trend and most-returned products
- Interactive category & payment filters

**Insight:** Dairy & Bakery gets returned most by count, but Grocery loses the most *value* — and returns peak in the late afternoon (4–6 PM).

---

## Key Measures (DAX)

`Net Revenue` · `Profit` · `Margin %` · `Avg Transaction Value` · `Transactions` · `Running Total Revenue` · `Return Count` · `Returned Value` · `Loss-Making Returns`

## Data Model

Built on a simple star-style model:
- **Calendar** — date dimension for time intelligence
- **monthly_summary** — aggregated sales & profit by month
- **product_summary** — product-level revenue, units, and margin
- **returns** — transaction-level returns data

## Tools Used

- **Power BI Desktop** — DAX measures, Power Query transformations, and data modeling

## How to Use

1. Download `Retail_Analytics_Dashboard.pbix` from this repo.
2. Open it in **Power BI Desktop** (free from Microsoft).
3. Switch between the three pages and use the slicers to explore.

---

*Data analytics portfolio project.*
