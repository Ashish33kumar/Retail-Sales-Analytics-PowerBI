# Retail Sales Analytics | Power BI

## Project Overview

An end-to-end retail sales analytics project developed in Microsoft Power BI to analyze sales performance, product profitability, customer behavior, store performance, and sales channel contribution for the Corvellan Home & Living dataset.

The project transforms transactional data into interactive dashboards and actionable business insights to support data-driven decision-making.

## Business Objectives

- Monitor revenue, orders, profitability, and return rates.
- Analyze monthly sales trends and year-over-year performance.
- Identify top-performing products and categories.
- Understand customer behavior and retention.
- Evaluate store and sales channel performance.
- Provide actionable business recommendations.

## Tools & Technologies

- Microsoft Power BI Desktop
- Power Query
- DAX (Data Analysis Expressions)
- Star Schema Data Modelling
- Data Visualization
- GitHub

## Data Model

The project uses a star schema consisting of one fact table and five dimension tables.

**Fact Table**
- fact_order_line

**Dimension Tables**
- dim_date
- dim_product
- dim_customer
- dim_store
- dim_channel

![Data Model](Screenshots/07_Data_Model.png)

## Key Performance Indicators

| KPI | Reported Value |
|---|---:|
| Total Revenue | $838.47M |
| Total Orders | 426,844 |
| Average Order Value | $1,964.34 |
| Merchandise Profit | $438.75M |
| Merchandise Margin | 52.33% |
| Return Rate | 6.01% |
| Active Stores | 36 |
| Revenue per Store | $23.29M |

## Dashboard Pages

### 1. Home

Central navigation page providing access to the analytical dashboards.

![Home](Screenshots/01_Home.png)

### 2. Executive Overview

Provides a consolidated view of key business metrics, monthly revenue trends, regional performance, and product category contribution.

![Executive Overview](Screenshots/02_Executive_Overview.png)

### 3. Product Performance

Analyzes product sales, category performance, merchandise profitability, discounts, and returns.

![Product Performance](Screenshots/03_Product_Performance.png)

### 4. Customer Analytics

Evaluates customer purchasing behavior, customer segments, loyalty, and repeat customer performance.

![Customer Analytics](Screenshots/04_Customer_Analytics.png)

### 5. Store & Channel Performance

Compares store revenue, sales channel contribution, monthly channel trends, and detailed store performance.

![Store and Channel Performance](Screenshots/05_Store_Channel_Performance.png)

### 6. Business Insights & Recommendations

Summarizes key analytical findings and proposed business actions.

![Business Insights](Screenshots/06_Business_Insights.png)

## Key Business Insights

- The business generated $838.47 million in revenue across 426,844 orders.
- Showroom sales contributed 49.71% of total revenue.
- Website sales contributed 28.87% of total revenue.
- Showroom and Website collectively accounted for 78.58% of revenue.
- Corvellan Bethesda was the highest revenue-generating store, contributing $44.21 million.
- The reported merchandise margin was 52.33%, with a return rate of 6.01%.

## Business Recommendations

- Increase average order value through product bundling and cross-selling.
- Prioritize showroom and website performance while evaluating mobile app growth opportunities.
- Evaluate successful practices at high-performing stores.
- Focus on profitable products and assess discount effectiveness.
- Investigate high-return products and improve product quality and descriptions.
- Develop targeted customer retention strategies.

## Power BI Features Implemented

- Data cleaning and transformation
- Star schema modelling
- One-to-many relationships
- DAX measures and calculated metrics
- Time intelligence calculations
- YoY, MoM and YTD analysis
- Interactive slicers
- Top N filtering
- Conditional formatting
- Bookmarks and reset filter buttons
- Page navigation
- Data and DAX validation

## Data Validation

The project includes a dedicated validation page for reviewing data quality, transaction coverage, KPI calculations, time intelligence measures, and filter interactions.

![DAX Validation](Screenshots/08_DAX_Validation.png)

## Dataset Information

- Dataset: Corvellan Home & Living
- Source: https://www.kaggle.com/datasets/dataforbicom/retail-sales-data-model-for-power-bi-and-sql?utm_source=chatgpt.com
- Transaction Period: January 1, 2024 – December 31, 2025
- Project Type: Retail Sales Analytics Portfolio Project

## How to Use

1. Download the Power BI project file, if available.
2. Open it using Microsoft Power BI Desktop.
3. Navigate through the dashboard pages.
4. Use interactive slicers to explore business performance.
5. Review the Business Insights page for findings and recommendations.

## Conclusion

This project demonstrates practical skills in data preparation, data modelling, DAX calculations, business intelligence reporting, and communicating actionable insights through interactive Power BI dashboards.

## Author

Ashish kumar

Aspiring Data Analyst | Power BI | SQL | Excel
