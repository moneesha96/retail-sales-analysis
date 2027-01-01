# Retail Sales Analysis

Project Overview

This project analyses retail sales data to understand business performance, revenue trends, product profitability and regional sales.

Business Objectives

* Analyse total sales and profit.
* Identify best-selling products.
* Evaluate regional performance.
* Identify monthly sales trends.
* Provide actionable business recommendations.

Tools

* Microsoft Excel
* SQL
* Power BI (planned)
* GitHub

Project Workflow

1. Data collection
2. Data cleaning
3. Exploratory data analysis
4. SQL analysis
5. Dashboard development
6. Business insights and recommendations

## Data Cleaning and Preparation

Microsoft Excel was used to prepare the Superstore dataset for analysis.

### Cleaning Process

- Preserved the original dataset.
- Renamed unclear column headings.
- Converted the dataset into an Excel table.
- Formatted dates, currency and percentages.
- Checked for missing values.
- Checked for duplicate records.
- Checked data types and shipping dates.
- Documented the cleaning process.

### Data Quality Findings

- Total records: 9,994
- Total columns: 21
- Unique orders: 5,009
- Missing postal codes: 11
- Duplicate Row IDs: 0
- Records removed: 0

The missing postal codes were left blank because the records still contained useful sales and profit information.

The dataset is now ready for sales and profitability analysis.

## Exploratory Data Analysis — Excel

Microsoft Excel was used to calculate six key performance indicators to understand Superstore's sales and profitability between 2016 and 2019.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Total Quantity Sold | 37,873 |
| Total Orders | 5,009 |
| Profit Margin | 12.47% |
| Average Order Value | $458.61 |

### Key Findings

- Superstore generated approximately $2.30 million in sales.
- The business was profitable overall, generating approximately $286,397 in profit.
- Superstore sold 37,873 units across 5,009 unique orders.
- The business generated $12.47 in profit for every $100 in sales.
- Customers spent an average of $458.61 per order.

### Excel Skills Used

- SUM function
- COUNTA function
- UNIQUE function
- Structured table references
- KPI calculations
- Number and percentage formatting
- Business data interpretation

### Next Steps

- Analyse sales and profit by category.
- Identify best-selling and loss-making products.
- Compare regional performance.
- Investigate sales trends over time.

Note: Currency is assumed to be USD. KPIs are based on recorded Orders data before any separate returns adjustment.

## Detailed Excel Analysis

Microsoft Excel was used to investigate sales performance, loss-making transactions, product categories, geographical regions and discount levels.

### Key Findings

- The highest individual sale generated $22,638.48 in revenue but made a loss of $1,811.08.
- 1,871 sales records generated a loss, representing 18.72% of all records.
- Loss-making records generated combined losses of $156,131.29.
- Technology was the most profitable category, generating $145,454.95 in profit.
- Furniture had the lowest category profit margin of 2.49%.
- The West region generated the highest regional profit of $108,418.45.
- Furniture sales in the Central region generated a combined loss of $2,871.05.
- All 922 records with discounts of 50% or above generated a loss.

### Discount Analysis

| Discount Level | Profit | Profit Margin |
|---|---:|---:|
| No Discount | $320,987.60 | 29.51% |
| Low Discount | $100,785.47 | 11.91% |
| Medium Discount | -$38,310.58 | -15.99% |
| High Discount | -$97,065.48 | -78.82% |

Discount groups were defined as 0%, above 0% to below 30%, 30% to below 50%, and 50% or above.

### Initial Business Recommendations

- Review heavily discounted products and pricing strategies.
- Investigate low-profit Furniture products.
- Analyse Furniture performance in the Central region.
- Identify successful products and sales strategies within Technology and the West region.

### Excel Skills Used

- Sorting and filtering
- Multiple filter conditions
- Top 10 filters
- MAX and MIN
- COUNTIF and SUMIF
- SUBTOTAL
- IFERROR
- Category and regional analysis
- Discount and profitability analysis
- Business insights and recommendations

### Analysis Limitations

Currency is assumed to be USD. Results are based on recorded order lines before separate returns adjustments. Discount analysis identifies relationships with profitability but does not establish causation.

## Excel Pivot Table Analysis

Excel pivot tables were used to analyse 9,994 sales records and identify business performance across categories, regions, products and time periods.

### Analysis Performed

- Category sales and profitability analysis
- Regional sales and profitability analysis
- Sub-category and individual product analysis
- Monthly, quarterly and yearly sales analysis
- Year-over-year sales and profit growth
- Seasonal sales patterns

### Annual Business Performance

| Year | Total Sales | Total Profit |
|---|---:|---:|
| 2016 | $484,247.50 | $49,543.97 |
| 2017 | $470,532.51 | $61,618.60 |
| 2018 | $609,205.60 | $81,795.17 |
| 2019 | $733,215.26 | $93,439.27 |

### Key Findings

- Technology generated the highest category profit.
- Copiers generated the highest sub-category profit of $55,617.82.
- Tables generated the largest sub-category loss of $17,725.48.
- The Canon imageCLASS 2200 Advanced Copier was the most profitable product by product name.
- The Cubify CubeX 3D Printer Double Head Print generated the largest product-level loss of $8,879.97.
- Annual sales increased by approximately 51.41% between 2016 and 2019.
- Profit increased every year.
- Q4 generated the highest sales in all four years.
- November 2019 generated the highest monthly sales.

### Business Recommendations

- Review pricing and discounts for loss-making products.
- Investigate successful technology and copier products.
- Review furniture profitability in the Central region.
- Prepare inventory and staffing ahead of the fourth quarter.

### Excel Skills Used

- Pivot tables
- Rows, Columns, Values and Filters
- Hierarchical data analysis
- Expanding and collapsing groups
- Pivot table sorting and filtering
- Conditional formatting
- Date grouping
- Year-over-year growth calculations
- Business trend analysis

### Analysis Limitations

Currency is assumed to be USD. Product rankings are grouped by product name. Analysis is based on recorded order data before separate returns adjustments. Observed patterns do not establish causation.

## Excel Data Visualisation

Created 11 Excel charts to communicate sales trends, profitability, category contributions and business performance.

### Visualisations Created

- Annual Sales Performance
- Monthly Sales Trend
- Annual Profit Trend
- Profit by Category
- Profit by Region
- Top 5 Products by Profit
- Sales Share by Category
- Profit Share by Category
- Profit by Discount Level
- Profit Margin by Discount Level
- Top 3 Loss-Making Products

### Key Business Findings

- Annual profit increased by approximately 88.60% between 2016 and 2019.
- Technology contributed 50.79% of overall profit.
- Furniture generated approximately 32.30% of total sales but only 6.44% of total profit.
- West was the most profitable region.
- The Canon imageCLASS 2200 Advanced Copier was the most profitable product by product name.
- Discounts of 50% or above were associated with a negative profit margin of 78.82%.
- All 922 sales records with discounts of 50% or above generated a loss.

### Business Recommendations

- Review furniture pricing and profitability.
- Investigate heavily discounted products.
- Identify successful products and regional sales strategies.
- Prepare inventory ahead of the strong fourth-quarter sales period.

### Excel Skills Demonstrated

- Column charts
- Line charts
- Horizontal bar charts
- Doughnut charts
- Percentage contribution calculations
- Absolute cell references
- Positive and negative value visualisation
- Chart formatting and design
- Business insight communication

### Analysis Limitations

- Currency is assumed to be USD.
- Product performance is grouped by product name.
- Separate returns adjustments have not been applied.
- Discount analysis identifies associations rather than proving causation.

## Excel Dashboard

Developed a partially interactive Excel dashboard to analyse Superstore's retail sales and profitability between 2016 and 2019.

### Dashboard Features

- Six formula-linked KPI cards
- Five business performance charts
- Region and Category slicers
- Interactive sales and profit KPIs
- Interactive monthly sales trend
- Conditional formatting for negative profit
- Business insights and recommendations

### Key Performance Indicators

| KPI | Overall Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Units Sold | 37,873 |
| Average Order Value | $458.61 |

### Key Business Findings

- Q4 generated the highest sales in all four years.
- Technology contributed 50.79% of overall profit.
- Furniture had the lowest category profit margin at 2.49%.
- West was the most profitable region.
- Furniture in the Central region generated a loss of $2,871.05.
- All 922 sales records with discounts of 50% or above generated a loss.

### Business Recommendations

- Prepare inventory and staffing ahead of Q4.
- Investigate successful technology products and pricing strategies.
- Review furniture pricing, costs and discounts.
- Investigate heavy discount policies and their relationship with profitability.

### Excel Skills Demonstrated

- Data cleaning and validation
- Excel tables and structured references
- Business KPI calculations
- Sorting and filtering
- PivotTables and PivotCharts
- Data visualisation
- Dashboard design
- Slicers and report connections
- Conditional formatting
- Dashboard testing
- Business insight generation

### Dashboard Limitations

The Region and Category slicers control Filtered Sales, Filtered Profit and the Monthly Sales Trend. The remaining KPIs, charts and recommendations represent the complete dataset.

Currency is assumed to be USD. Results are based on recorded order lines before any separate returns adjustment. The discount analysis identifies associations rather than proving causation.

## SQL Database Setup and Data Validation

### Tools Used

- PostgreSQL
- pgAdmin
- Microsoft Excel
- CSV

### Database Setup

- Created a PostgreSQL database named `superstore`.
- Created an orders table containing 21 columns.
- Assigned appropriate data types to each column.
- Used Row ID as the primary key.
- Exported the cleaned Excel dataset to CSV.
- Imported 9,994 sales records into PostgreSQL.

### SQL Data Cleaning

During the CSV import, 11 missing postal codes were stored as empty strings instead of NULL values.

I investigated the issue using SQL and corrected the affected records using an UPDATE statement with a WHERE condition.

After the correction, all 9,994 records were preserved, with 11 NULL postal codes and no empty postal codes.

### Data Quality Checks

- Record and column counts
- Duplicate Row IDs
- Unique orders and customers
- Missing values
- Order and shipping dates
- Numeric value validation
- Business KPI reconciliation with Excel

### SQL Skills Practised

- CREATE TABLE
- SELECT and FROM
- DISTINCT
- LIMIT
- AS aliases
- COUNT, SUM, MIN and MAX
- ROUND
- UPDATE and SET
- WHERE
- IS NULL
- ORDER BY
- Calculated columns

### SQL Scripts Developed

| File | Purpose |
|---|---|
| 00_sql_fundamentals.sql | SQL fundamentals and practice |
| 01_database_setup.sql | Database and table creation |
| 02_data_import_validation.sql | Import validation and data cleaning |
| 03_data_quality_audit.sql | SQL data quality checks |
| 04_first_business_queries.sql | Initial business queries |

### Next Steps

Continue developing SQL skills through filtering, sorting, aggregation, grouping and joining tables to answer more detailed business questions.


## SQL Data Retrieval and Business Exploration

Following the successful setup of the PostgreSQL
database, I used SQL to explore the Superstore
dataset and retrieve relevant business information.

### Tools Used

- PostgreSQL
- pgAdmin
- Microsoft Excel
- GitHub

### Data Quality Verification

I completed a consolidated data quality audit
to compare the PostgreSQL database against
the original Excel analysis.

All 15 consolidated audit checks matched
the expected results.

| Data Quality Check | Result |
|---|---:|
| Total Records | 9,994 |
| Total Columns | 21 |
| Unique Row IDs | 9,994 |
| Duplicate Row IDs | 0 |
| Unique Orders | 5,009 |
| Unique Customers | 793 |
| Missing Postal Codes | 11 |
| Missing Sales | 0 |
| Missing Profit | 0 |
| Invalid Shipping Dates | 0 |

### Business KPI Reconciliation

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Units Sold | 37,873 |
| Total Orders | 5,009 |
| Profit Margin | 12.47% |
| Average Order Value | $458.61 |

The SQL results matched the previously
calculated Excel business KPIs.

### SQL Data Exploration

I explored the dataset using SQL queries to:

- Retrieve specific business information.
- Identify unique product categories.
- Identify geographical regions.
- Explore customer segments.
- Identify unique shipping methods.
- Count unique orders and customers.
- Retrieve top-performing sales records.
- Investigate loss-making sales records.
- Retrieve smaller sections of the dataset.
- Create readable business column headings.

### Calculated Business Metrics

I created calculated columns in SQL to analyse:

- Profit margin
- Sales per unit
- Profit per unit
- Discount percentage
- Implied cost
- Shipping duration

These calculations helped me explore
profitability, pricing and operational performance.

### Key Business Findings

- The dataset contains 9,994 sales records
  representing 5,009 unique orders.

- Superstore serves 793 unique customers
  across three customer segments.

- The business operates across four geographical
  regions and three main product categories.

- The highest individual sale generated
  $22,638.48 in revenue but recorded
  a loss of $1,811.08.

- Revenue alone is not a reliable measure
  of business profitability.

### SQL Skills Demonstrated

- SELECT and FROM
- DISTINCT
- COUNT and COUNT(DISTINCT)
- ORDER BY
- ASC and DESC
- LIMIT and OFFSET
- Column aliases using AS
- Mathematical calculations
- ROUND
- NULLIF
- Date calculations
- Business data interpretation

### SQL Script

The SQL queries for this stage are organised
in the local project file:

`05_data_retrieval.sql`

### Analysis Limitations

- Each sales record represents an order line
  rather than necessarily a complete order.

- Implied cost is calculated from sales minus
  reported profit and is not a separately
  recorded accounting cost.

- Shipping duration represents the time
  between ordering and dispatch, not delivery.

- Currency is assumed to be USD.

- Results are calculated before any separate
  returns adjustment.

### Next Steps

The next stage will focus on SQL filtering
and sorting to investigate specific business
conditions and performance patterns.


## SQL Business Analysis

I used PostgreSQL to analyse sales,
profitability and business performance.

### Analysis Performed

- Calculated business KPIs.
- Analysed sales and profit by category.
- Compared regional performance.
- Investigated customer segments.
- Identified loss-making sub-categories.
- Practised INNER JOIN and LEFT JOIN.
- Classified sales and discount levels.

### Key Business Findings

- Total sales were $2,297,200.86.
- Total profit was $286,397.02.
- Overall profit margin was 12.47%.
- Technology generated the highest category profit.
- Furniture had the lowest category profit margin.
- West generated the highest regional profit.
- Central Furniture generated a loss of $2,871.05.
- Discounts of 50% or more were associated
  with significant losses.

### SQL Skills Demonstrated

- SUM, COUNT, AVG, MIN and MAX
- COUNT(DISTINCT)
- ROUND and NULLIF
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Basic Common Table Expressions (CTEs)
- CASE WHEN

### SQL Script

`07_advanced_sql_analysis.sql`

### Limitations

Currency is assumed to be USD.
The dataset contains individual order line items.
Results are before separate returns adjustments.
JOIN practice uses illustrative records and
summaries derived from the orders table.

### Next Steps

Complete final SQL business recommendations
and prepare the Power BI dashboard.


## Final SQL Business Analysis and Recommendations

I completed a detailed business analysis using
PostgreSQL and pgAdmin.

The SQL results were compared with the Excel
analysis to verify consistency.

### Key Performance Indicators

| KPI | Result |
|---|---:|
| Total Sales | $2,297,200.86 |
| Total Profit | $286,397.02 |
| Profit Margin | 12.47% |
| Total Orders | 5,009 |
| Unique Customers | 793 |
| Units Sold | 37,873 |
| Average Order Value | $458.61 |

### Key Findings

- Technology generated the highest category profit.
- Furniture had a profit margin of only 2.49%.
- West generated the highest regional profit.
- Central Furniture generated a loss of $2,871.05.
- Tables, Bookcases and Supplies generated losses.
- Discounts of 50% or more were associated with
  significant losses.
- Q4 generated the highest sales in every year.
- Annual sales and profit were highest in 2019.

### Business Recommendations

1. Review Furniture pricing, costs and discounts.
2. Investigate heavy discount policies.
3. Improve profitability in Central Furniture.
4. Support high-performing Technology products.
5. Prepare inventory and staffing for Q4 demand.

### SQL Skills Demonstrated

- Data cleaning and validation
- Data retrieval and filtering
- Sorting and comparison operators
- Aggregation and business KPI calculations
- GROUP BY and HAVING
- INNER JOIN and LEFT JOIN
- Basic CTEs and CASE WHEN
- Date-based business analysis

### Final SQL Script

08_final_business_analysis.sql

### Limitations

Currency is assumed to be USD.
The analysis covers historical data from 2016-2019.
Results are before separate returns adjustments.
Discount analysis shows association, not causation.
JOIN practice used illustrative records and
summaries derived from the orders table.

### Next Steps

Develop a Power BI dashboard to communicate
the business findings through visual reporting.



## Project Status

- [x] Project setup
- [x] Dataset understanding
- [x] Data cleaning and preparation
- [x] Business KPI calculations
- [x] Detailed Excel analysis
- [x] Excel PivotTable analysis
- [x] Excel data visualisation
- [x] Interactive Excel dashboard
- [x] SQL database setup and data import
- [x] Initial SQL data cleaning
- [x] Final SQL data quality verification
- [x] SQL fundamentals and data retrieval
- [x] SQL filtering and sorting
- [x] SQL aggregation and business KPIs
- [x] SQL grouping and business analysis
- [x] SQL joins and conditional analysis
- [x] Final SQL business recommendations
- [ ] Power BI dashboard
- [ ] Final business recommendations
- [ ] Final portfolio preparation
