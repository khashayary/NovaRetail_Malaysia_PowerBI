# Business Requirements and Validation Benchmarks

## Management Questions

* What are total sales, total cost, gross profit and profit margin?
* How do sales and profit change by month?
* Which products and categories contribute most to sales and profit?
* Which stores, states and regions perform best?
* How do customer segments and sales channels compare?
* How do recorded discounts affect transaction revenue and gross profit?

## Key Performance Indicators

| KPI | Definition | Expected result (unfiltered) |
| --- | --- | ---: |
| Total Sales | Sum of Quantity × related UnitPrice × (1 minus Discount) per transaction | RM 252,045.25 |
| Total Cost | Sum of Quantity × related UnitCost per transaction | RM 146,204.00 |
| Gross Profit | Total Sales minus Total Cost | RM 105,841.25 |
| Profit Margin | Gross Profit divided by Total Sales | 41.99% |
| Total Orders | Distinct count of TransactionID | 360 |
| Units Sold | Sum of Quantity | 2,052 |
| Average Order Value | Total Sales divided by Total Orders | RM 700.13 |

Use the product master table for prices and costs. Treat blank discounts as zero for this exercise. Use safe division for ratios and format currency in MYR. Profit margin is a weighted ratio of totals, not an average of row margins.

## Report Page Requirements

### Page 1: Executive Sales Overview

Include KPI cards for Total Sales, Total Cost, Gross Profit, Profit Margin and Total Orders. Show monthly sales and gross profit trends, sales by category and sales by channel. Add date, region and channel slicers.

### Page 2: Product and Category Analysis

Include Total Sales, Gross Profit, Units Sold and Profit Margin cards. Show product rankings by sales, category profit and sales, and a product matrix with measures. Add category and product slicers.

### Page 3: Regional and Customer Insights

Include Total Sales, Gross Profit, Total Orders and Average Order Value cards. Compare sales by region, store and customer segment, with a store performance matrix. Add region, state and segment slicers.

Use consistent page layouts, labels, currency formatting, navigation and accessible contrast. Chart selections are proposed teaching defaults; alternative visuals are acceptable if the business questions are answered.

## Data Quality Benchmarks

| Check | Expected result |
| --- | ---: |
| Raw rows excluding header | 366 |
| Completely blank rows | 1 |
| Exact duplicate rows beyond first occurrence | 5 |
| Final records | 360 |
| Unique transaction IDs | 360 |
| Missing discounts after deduplication | 1 |
| ID fields with leading or trailing spaces after deduplication | 14 |
| Raw channel variants | 6 |
| Standardized channel values | 2 |
| Unmatched ProductID, StoreID or CustomerID after trimming | 0 |

These benchmarks were independently computed from the supplied Excel data, not by executing the finished Power BI report. Confirm them in Power BI before publication. The dataset contains only 2025 transactions, so year over year analysis is outside scope.
