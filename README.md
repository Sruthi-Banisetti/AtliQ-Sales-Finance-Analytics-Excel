# AtliQ Hardware – Sales & Finance Analytics (Excel)

Sales and finance analysis of AtliQ Hardware using Excel, Power Query and Power Pivot.

## Business Problem
AtliQ Hardware sells computer hardware in 23 countries. Its sales tripled in 2021, but management had no clear reports to answer:
1. Are markets hitting their sales targets?
2. Which markets, divisions and products drive growth?
3. Is the growth profitable, and where are margins falling?

## Solution
- Cleaned and combined raw sales, cost and target data using **Power Query**.
- Built a **data model** in Power Pivot linking customers, products, markets and dates.
- Created **DAX measures** for Net Sales, COGS, Gross Margin, GM%, YoY growth and target variance.
- Built **sales reports**: Market vs Target, Division, Top Products, Top Countries and New Products.
- Built **finance reports**: P&L by Market and GM% by Quarter and Sub-Zone.

## Tools Used
- **Power Query** – data cleaning and transformation
- **Power Pivot** – data model and relationships
- **DAX** – calculated measures
- **Pivot Tables** – reports with filters
- **Conditional Formatting** – heatmaps and data bars

## Sales Analysis

![Market Performance vs Target](photos/mpvst.JPG)

- Sales grew from $196.7M (2020) to $598.9M (2021), up 204.5%.
- Every market missed its 2021 target. Total shortfall: $54.9M (8.4%).
- USA and India had the biggest gaps in dollars.
- Top 5 countries made up 61% of sales. India alone was 27%.

## Finance Analysis

![P&L for Markets](photos/pl.JPG)

- India is the largest market ($161.3M) but has a low 32% gross margin.
- New Zealand (48.2%), Japan (46.5%) and UK (45.1%) have the highest margins.
- Germany (26.2%) and Norway (29.5%) have the lowest.

![GM% by Sub-Zone](photos/gm.JPG)

- India's GM% dropped from 42.4% (2019) to 32.0% (2021).
- Most sub-zones declined to about 38% by 2021.

## Problems Solved
1. **Target tracking:** Shows that every market missed its 2021 target, a total shortfall of $54.9M (8.4%), with the USA and India the biggest gaps.
2. **Profitability visibility:** Shows that sales tripled but margins fell. India's GM% dropped from 42.4% to 32.0%.
3. **Where to act:** Pinpoints low-margin markets (India, Germany, Norway) for review and high-margin markets (New Zealand, Japan, UK) to learn from.

## Recommendations
- Review pricing and costs in low-margin markets: India, Germany and Norway.
- Focus on closing the target gap in the USA and India.
- Learn from high-margin markets (New Zealand, Japan, UK) and apply what works elsewhere.

## Reports
- [Sales reports](Sales-Analysis/)
- [Finance reports](Finance-Analysis/)

## How to Download and Use
1. Click the green **Code** button → **Download ZIP**, then unzip it.
2. Open the PDF reports in any PDF viewer or browser.
3. Open the Excel file, click **Enable Content**, then **Data → Refresh All**.
4. Use the filters to view results by region, market, division or year.
