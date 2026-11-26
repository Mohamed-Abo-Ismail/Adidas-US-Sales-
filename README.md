# Adidas US Sales Dashboard | Power BI

An interactive Power BI dashboard that turns raw Adidas US retail sales records into a clear view of sales, profit, products, regions and sales channels.

![Dashboard preview](images/dashboard.png)

---

## 1. Problem Statement

Adidas sells through several retailers and three sales channels (in-store, outlet and online) across five US regions. The raw data is a flat table of thousands of invoice lines, so it is hard to answer basic business questions quickly:

- How much did we sell, and how much of it was profit?
- Which products drive the most revenue?
- Which regions and sales channels contribute the most?
- Where should the business focus to grow?

**Goal:** build a clean data model and an interactive dashboard that answers these questions in one page, with filters for state, year and sales method.

---

## 2. Dataset

Adidas US sales data (2020-2021), one row per invoice line.

| Column | Description |
|---|---|
| Retailer, Retailer ID | Retailer name and its ID |
| Invoice Date, Month | Date of the sale and its month |
| Region, State, City | Location of the sale |
| Product | Product category (men's/women's, apparel/street/athletic footwear) |
| Price per Unit, Units Sold | Unit price and quantity |
| Total Sales, Operating Profit, Operating Margin | Revenue, profit and margin |
| Sales Method | In-store, Outlet or Online |

---

## 3. Tools

- **Power Query** for cleaning and transformation
- **Power BI Desktop** for data modeling and visuals
- **DAX** for measures and the date table
- **Excel / CSV** as the data source
- **Figma** for the dashboard layout concept

---

## 4. Data Cleaning and Transformation (Power Query)

1. Loaded the source file into a staging query, `Adidas_Raw`, with load disabled so it does not enter the model.
2. Promoted headers and set the correct data types: `Invoice Date` as Date, `Retailer ID` as Whole Number, `Price per Unit` / `Total Sales` / `Operating Profit` as decimals, text columns as Text.
3. Checked column quality (valid / error / empty) and confirmed there were no errors or blanks in the key columns.
4. Created one query per dimension by referencing `Adidas_Raw`, keeping only the needed columns and removing duplicates.
5. Created `Fact_Sales` as the table of transactions, with the numeric measures (`Price per Unit`, `Units Sold`, `Total Sales`, `Operating Profit`).
6. Built `Dim_Date` with Year, Quarter and Month for time analysis.
7. Renamed all queries and columns with clear, consistent names.

---

## 5. Data Model (Star Schema)

| Table | Type | Main columns |
|---|---|---|
| `Fact_Sales` | Fact | Invoice Date, Price per Unit, Units Sold, Total Sales, Operating Profit |
| `Dim_Date` | Dimension | Invoice Date, Month, Quarter, Year |
| `Dim_Retailer` | Dimension | Retailer ID |
| `Dim_Product` | Dimension | Product |
| `Dim_Location` | Dimension | Region, State, City |
| `Dim_SalesMethod` | Dimension | Sales Method |

All relationships are **one-to-many** from each dimension to the fact table, with single-direction filtering.

---

## 6. DAX Measures

```DAX
Total Sales   = SUM(Fact_Sales[Total Sales])
Total Profit  = SUM(Fact_Sales[Operating Profit])
Total Units   = SUM(Fact_Sales[Units Sold])
Transactions  = COUNTROWS(Fact_Sales)
```

Ratios use `DIVIDE` to avoid divide-by-zero errors, for example:

```DAX
Operating Margin % = DIVIDE([Total Profit], [Total Sales])
```

---

## 7. Dashboard Overview

| Visual | Purpose |
|---|---|
| KPI cards | Total Sales, Total Profit, Total Units, Transactions |
| Line chart | Sales trend by quarter |
| Donut chart | Sales share by sales method |
| Bar chart | Products ranked by sales |
| Pie chart | Sales share by region |
| Slicers | State, Year, Sales Method |

**Design:** navy and white theme, consistent card styling, and the brand logo in the header for a clean, professional look.

---

## 8. Key Insights

Based on the unfiltered dashboard:

- **Total sales: $899.9M** and **total operating profit: $332.1M**, about a **36.9%** overall margin (profit ÷ sales), from roughly 2M units and 10K transactions.
- **In-store is the biggest channel (39.6%)**, followed by Outlet (32.9%) and Online (27.5%).
- **West is the top region (30%)**, then Northeast (20.7%), Southeast (18.1%), South (16.1%) and Midwest (15.1%).
- **Men's Street Footwear is the best-selling product**, followed by Women's Apparel and Men's Athletic Footwear. Women's Athletic Footwear is the lowest of the six.

---

## 9. Solutions and Recommendations

1. **Protect the strongest areas:** keep stock and promotions focused on Men's Street Footwear, Women's Apparel and the West region.
2. **Grow online sales:** online is the smallest channel, so it has the most room to grow through targeted campaigns and exclusive online offers.
3. **Lift weaker regions:** the Midwest and South contribute the least; test local promotions and retailer partnerships there.
4. **Support lower-selling products:** review pricing, visibility and marketing for Women's Athletic Footwear.
5. **Use margin, not only sales:** compare profit margin by product, region and channel before shifting investment.

---

## 10. Suggestions to Improve the Project

- Add **Operating Margin %** as a KPI card and a margin-by-product chart.
- Add **year-over-year and month-over-month growth** measures with `SAMEPERIODLASTYEAR`.
- Add a **monthly trend** and validate that the date relationship returns the same totals as the cards.
- Add pages for **Retailer analysis** and **State / City** drill-down.
- Use **surrogate keys** (index columns) for every dimension instead of text columns.
- Add **tooltip pages** and **drill-through** from region to state to city.
- Add **forecasting** for the sales trend.
- **Publish to Power BI Service** with a scheduled refresh.

---

## 11. Repository Structure

```
adidas-sales-powerbi/
├── Adidas_Sales_Dashboard.pbix
├── data/
│   └── Adidas_US_Sales.csv
├── images/
│   └── dashboard.png
└── README.md
```
---

## Author

**Mohamed**, Junior Data Analyst

- LinkedIn: `<your-link>`
- GitHub: `<your-link>`
