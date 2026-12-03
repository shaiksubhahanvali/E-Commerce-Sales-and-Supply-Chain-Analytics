# E-Commerce Sales & Supply Chain Analytics

**End-to-end Data Analytics Portfolio Project | MySQL · Power BI**

![MySQL](https://img.shields.io/badge/MySQL-SQL%20Analytics-4479A1?logo=mysql&logoColor=white)
![Power BI](https://img.shields.io/badge/Power%20BI-Business%20Intelligence-F2C811?logo=powerbi&logoColor=black)
![Project](https://img.shields.io/badge/Project-Portfolio-0F766E)

## Project overview

This project explores e-commerce sales, profitability, customer behaviour, market performance and supply chain efficiency using the DataCo Smart Supply Chain dataset. MySQL is used to prepare, validate and analyse the data, while Power BI provides an interactive four-page report for business decision-making.

The objective is to turn transactional data into a structured view of commercial and operational performance, identify areas for further investigation and demonstrate an end-to-end analytics workflow.

## Business problem

An e-commerce business needs to understand not only how much it sells, but also how profitable its products and markets are, how customers purchase, and how reliably orders are delivered. This analysis addresses the following questions:

- How are net sales, profit, profit margin and order value changing over time?
- Which products and categories generate the most sales, and which products are loss-making?
- How does profitability vary across discount groups?
- Which customer segments, countries and markets contribute to sales and profit?
- What proportion of customers purchase more than once?
- Which shipping modes and regions have higher late-order rates, and how do actual shipping days compare with scheduled days?

## Dataset

| Attribute | Description |
|---|---|
| Source | DataCo SMART SUPPLY CHAIN FOR BIG DATA ANALYSIS |
| Original records | 180,519 order-item records |
| Original columns | 53 |
| Grain | One order item per record (identified by `order_item_id`) |
| Subject areas | Orders, customers, products, geography, sales, discounts, profit and shipping |

**Dataset reference:** [Mendeley Data, version 5](https://data.mendeley.com/datasets/8gx2fvg2k6/5). Constante, Fabian; Silva, Fernando; Pereira, António (2019), DOI: [10.17632/8gx2fvg2k6.5](https://doi.org/10.17632/8gx2fvg2k6.5).

The raw CSV is not included in this repository. Download it from the original source and review the data-use terms. Exclude customer names, email addresses, passwords, street addresses and other unnecessary personal fields from public report files.

## Tools and skills

| Tool | Application |
|---|---|
| MySQL | Database creation, CSV import, data cleaning, validation, exploratory analysis and KPI queries |
| Power BI | Data modelling, DAX-based measures, interactive visualisations, slicers and page navigation |
| GitHub | Project documentation and version control |

## Analytics workflow

```mermaid
flowchart LR
    A[Source CSV] --> B[MySQL data preparation]
    B --> C[Validation and business analysis]
    B --> D[Power BI data model]
    D --> E[Measures and KPIs]
    E --> F[Interactive report]
    C --> G[Business interpretation]
    F --> G
```

### Data cleaning and validation

- Created the `dataco_analytics` database and defined data types for the supply chain table.
- Parsed order and shipping dates and converted selected blank fields to NULL.
- Checked record counts, missing values, unique order-item identifiers and invalid business values.
- Established `order_item_id` as the primary key.
- Standardised customer and order country names using a mapping table and join-based updates.
- Investigated financial consistency across sales, discounts, net sales and profit, including rounding tolerances.

### SQL business analysis

The SQL script contains 21 numbered business analysis queries in addition to data preparation and validation. It covers overall KPIs, descriptive statistics, annual and monthly trends, order status, discounts, product profitability, customer segments and repeat purchases, country and market performance, and delivery performance.

SQL concepts demonstrated include `GROUP BY`, `HAVING`, aggregate functions, `CASE`, `COUNT(DISTINCT ...)`, joins, CTEs, date functions, conditional aggregation and `NULLIF` for safe division.

[View SQL script](E_Commerce_Supply_Chain_Analysis.sql)

### Power BI data model

The report uses a fact-and-dimension modelling approach. The model diagram contains:

- `Fact_Supply_Chain` — central transaction table
- `Dim_Customer` — customer attributes
- `Dim_Product` — product attributes
- `Dim_Date` — time-based analysis
- `Dim_Geography` — markets and locations
- `Dim_Shipping` — shipping modes
- `Measure` — measures table
- `Customer_Type` — customer classification table

## Key performance indicators

| KPI | Business meaning |
|---|---|
| Net Sales | Recorded order-item totals after discounts |
| Total Profit | Sum of recorded order-item profit |
| Profit Margin | Total profit / net sales × 100 |
| Total Orders | Distinct order IDs |
| Total Customers | Distinct customer IDs |
| Average Order Value | Net sales / distinct orders |
| Repeat Customer Rate | Customers with more than one distinct order / total customers × 100 |
| Late Order Rate | Distinct late-delivery orders / distinct orders × 100 |

These definitions follow the SQL analysis. Recorded sales are not necessarily recognised revenue, since order statuses are analysed separately.

## Power BI report

### 1. Executive Overview

Tracks commercial and operational KPIs, monthly net sales trends, delivery performance, net sales by market and customer segment.

<!-- Add a screenshot: ![Executive Overview](Dashboard_Images/01_Executive_Overview.png) -->

### 2. Sales & Product Analysis

Explores top products and categories by net sales, loss-making products, average discount rate and profit margin by discount group.

<!-- Add a screenshot: ![Sales and Product Analysis](Dashboard_Images/02_Sales_Product_Analysis.png) -->

### 3. Customer & Market Analysis

Explores repeat and one-time customers, order frequency, average sales per customer, customer segment performance, leading countries and market profit margins.

<!-- Add a screenshot: ![Customer and Market Analysis](Dashboard_Images/03_Customer_Market_Analysis.png) -->

### 4. Supply Chain Analysis

Tracks late orders, on-time or early deliveries, canceled shipments, average shipping delay, late-order rates by shipping mode and region, and actual versus scheduled shipping days.

<!-- Add a screenshot: ![Supply Chain Analysis](Dashboard_Images/04_Supply_Chain_Analysis.png) -->

## Business applications and recommendations

The analysis supports the following decision areas. These are proposed actions to evaluate using the report, rather than claims of measured business improvements.

| Business area | Decision supported |
|---|---|
| Sales | Compare monthly and market-level trends when planning sales priorities. |
| Profitability | Investigate loss-making products and discount groups with lower margins before changing pricing. |
| Customer strategy | Compare segment value and repeat-purchase behaviour to inform retention initiatives. |
| Market strategy | Evaluate sales alongside profit margins before prioritising markets. |
| Logistics | Investigate shipping modes and regions with elevated late-order rates, accounting for order volumes. |

<!-- Add verified numeric findings from the unfiltered dashboard here when available. -->

## How to reproduce the project

1. Download `DataCoSupplyChainDataset.csv` from the dataset source above.
2. Open the SQL script in MySQL Workbench (MySQL 8.0 or later recommended for CTE support).
3. Replace `C:/YourFolder/DataCoSupplyChainDataset.csv` with your local CSV path. Enable `LOCAL INFILE` if required and permitted by your environment.
4. Run the database creation, import, validation and analysis sections in order. Review import warnings and query results.
5. If the Power BI report is included, open it in Power BI Desktop. Update the data-source connection or credentials as necessary to refresh the model.
6. Use the navigation and slicers to explore the four report pages.

## Project context

Originally completed during a SWYNEX Technologies internship, this repository presents the work as a consolidated personal portfolio case study, organised around business questions, analytical methods and reporting rather than individual internship tasks. The project is intended for learning and demonstration, not a claim of deployed business impact.
