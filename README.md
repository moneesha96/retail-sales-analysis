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

## Project Status

- [x] Project setup
- [x] Data understanding
- [x] Data cleaning and preparation
- [x] Business KPI calculations
- [x] Detailed Excel analysis
- [ ] Pivot table analysis
- [ ] Data visualisation
- [ ] Excel dashboard
- [ ] SQL analysis
- [ ] Power BI dashboard
- [ ] Final business recommendations
