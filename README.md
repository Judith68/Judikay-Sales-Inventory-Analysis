# Judikay Sales & Inventory Financial Analysis

## Project Overview

This project presents a sales and inventory financial analysis conducted using Microsoft Excel.

The analysis examines sales performance, revenue, costs, profitability, inventory levels, and sales trends from 2020 to 2025.

The objective was to transform raw sales and inventory data into meaningful business insights that can support better decisions around sales performance, inventory planning, and business growth.

---

## Business Questions

The analysis was designed to answer the following questions:

- How has revenue changed from 2020 to 2025?
- Which year generated the highest revenue and profit?
- Which months generated the highest and lowest revenue?
- Which weekdays generate the most revenue?
- How have costs and profits changed over time?
- How many units have been sold compared with remaining inventory?
- What does the overall profitability of the business look like?
- Which periods demonstrate stronger sales performance?
- How can historical sales trends support better inventory planning?

---

## Tools & Techniques

- Microsoft Excel
- Data Cleaning
- Data Transformation
- Data Analysis
- Pivot Tables
- Pivot Charts
- Excel Slicers
- KPI Cards
- Dashboard Design
- Financial Analysis
- Inventory Analysis
- Business Intelligence

---

## Dataset

The dataset contains sales and inventory information covering the period from 2020 to 2025.

Key fields include:

- Product ID
- Product Name
- Quantity in Stock
- Quantity Sold
- Cost Price
- Stock Price
- Date of Restock
- Revenue
- Year
- Month
- Weekday

---

## Analysis Process

The project followed the following workflow:

1. Cleaned and prepared the raw sales and inventory data.
2. Reviewed product, sales, cost, and inventory fields.
3. Created calculated fields required for the analysis.
4. Built Pivot Tables to summarize financial and inventory performance.
5. Created Pivot Charts to identify trends and patterns.
6. Added slicers for Product ID and Year to enable interactive filtering.
7. Designed an interactive Excel dashboard to present the findings.
8. Analyzed revenue, costs, profit, inventory, monthly performance, yearly performance, and weekday performance.

---

## Key Performance Indicators

| Metric | Value |
|---|---:|
| Total Revenue | NGN 128,551,890 |
| Total Cost | NGN 11,728,970 |
| Total Profit | NGN 116,822,920 |
| Profit Margin | 90.88% |
| Total Inventory Units | 1,379 |
| Units Sold (US) | 1,118 |
| Remaining Stock (RS) | 261 |
| Inventory Sell-Through Rate | 81.1% |

### Dashboard Abbreviations

The dashboard uses the following abbreviations:

- **US** = Units Sold
- **RS** = Remaining Stock

The **Total Inventory Units** figure represents the combined units sold and remaining stock:

**Units Sold + Remaining Stock = Total Inventory Units**

**1,118 + 261 = 1,379 units**

The inventory sell-through rate was calculated as:

**Units Sold ÷ Total Inventory Units × 100**

**1,118 ÷ 1,379 × 100 ≈ 81.1%**

This means approximately 81.1% of the recorded inventory units were sold, while approximately 18.9% remained in stock.

---

## Key Insights

### 1. Strong Revenue Growth

Revenue increased significantly throughout the period analyzed.

| Year | Revenue |
|---|---:|
| 2020 | NGN 5,286,000 |
| 2021 | NGN 8,129,200 |
| 2022 | NGN 10,749,000 |
| 2023 | NGN 19,159,500 |
| 2024 | NGN 32,873,000 |
| 2025 | NGN 52,355,190 |

Revenue increased from approximately NGN 5.3 million in 2020 to NGN 52.4 million in 2025, indicating substantial growth in sales performance over the period analyzed.

---

### 2. 2025 Was the Strongest Year

2025 recorded the highest annual revenue at approximately NGN 52.4 million.

It also generated the highest annual profit of approximately NGN 48.4 million.

This suggests that overall sales and profitability improved considerably over the six-year period.

---

### 3. Monthly Performance

February recorded the highest aggregated monthly revenue at approximately NGN 25 million.

September recorded the lowest aggregated monthly revenue at approximately NGN 5.7 million.

The difference between the strongest and weakest months suggests that sales performance varies considerably throughout the year.

These patterns could be useful when planning inventory purchases, promotions, and sales campaigns.

---

### 4. Weekday Performance

Wednesday generated the highest revenue among the weekdays analyzed, with approximately NGN 36.9 million.

Sunday generated approximately NGN 5.0 million, making it the lowest-performing weekday in terms of revenue.

This information could be useful when evaluating sales campaigns, staffing, promotional activities, and inventory availability around high-performing days.

---

### 5. Profitability

The business generated approximately NGN 116.8 million in total profit from NGN 128.6 million in revenue.

The calculated profit margin is approximately 90.88%.

The year-by-year analysis also shows a consistent increase in profit alongside revenue growth.

---

### 6. Inventory Performance

The analysis recorded a total of **1,379 inventory units** across the analyzed period.

- **Units Sold (US): 1,118**
- **Remaining Stock (RS): 261**

This means approximately **81.1%** of the recorded inventory units were sold, while approximately **18.9%** remained in stock.

The remaining inventory provides an opportunity to investigate products with relatively high unsold quantities and determine whether they require promotional strategies, pricing adjustments, or changes in purchasing decisions.

---

## Dashboard

The Excel dashboard provides an interactive overview of the company's sales and inventory performance.

### Dashboard Features

- Total Revenue
- Total Cost
- Total Profit
- Profit Margin
- Total Inventory Units
- Units Sold (US)
- Remaining Stock (RS)
- Revenue by Year
- Profit by Year
- Revenue & Profit by Month
- Revenue by Weekday
- Cost by Year
- Product ID filter
- Year filter

### Interactive Filters

The dashboard contains filters that allow users to analyze the data from different perspectives.

#### Product ID Filter

Users can select individual Product IDs to examine the financial and sales performance associated with specific products.

#### Year Filter

Users can select individual years from 2020 to 2025 to analyze performance for a particular period.

---

## Dashboard Preview

![Judikay Sales & Inventory Dashboard](Dashboard/sales_inventory_dashboard.png)

---

## Business Recommendations

Based on the analysis, the following actions could be considered:

### 1. Focus on High-Performing Periods

The business could increase inventory availability and marketing activities around periods with consistently higher sales performance.

### 2. Investigate Low-Performing Periods

Lower-performing months and weekdays could be investigated to understand whether the differences are caused by customer demand, inventory availability, pricing, or promotional activity.

### 3. Monitor Remaining Stock

The analysis shows 261 units remaining in stock.

Products with relatively high remaining quantities should be monitored to reduce the risk of slow-moving inventory.

Possible strategies include:

- Promotional campaigns
- Discounts
- Bundled offers
- Targeted marketing
- Product-specific promotions

### 4. Improve Inventory Planning

Historical sales trends can be used to estimate future demand and determine appropriate stock levels.

The significant increase in revenue from 2020 to 2025 suggests that inventory planning should account for the business's growth trajectory.

### 5. Leverage High-Performing Sales Days

Wednesday generated the highest aggregated revenue among the weekdays analyzed.

The business could investigate customer purchasing behavior on high-performing days and consider scheduling promotions or campaigns around these periods.

---

## Project Files

```text
Judikay_Sales_Inventory_Analysis/
│
├── Dashboard/
│   └── sales_inventory_dashboard.png
│
├── Judikay_Sales_Inventory_Analysis.xlsx
│
└── README.md