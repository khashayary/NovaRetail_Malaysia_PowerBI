# Data Dictionary

The original source consists of three Excel workbooks and four worksheets. Keep the source files unchanged. Data types below are recommended Power BI types, not a guarantee of the raw Excel cell types.

## Sales

[01_NovaRetail_Sales.xlsx](../data/01_NovaRetail_Sales.xlsx), worksheet `Sales`. 366 rows excluding headers, including one completely blank row. Expected clean count: 360.

| Field | Type | Meaning |
| --- | --- | --- |
| TransactionID | Text | Unique transaction identifier after cleaning |
| OrderDate | Date | Transaction date |
| ProductID | Text | Foreign key to Products |
| StoreID | Text | Foreign key to Stores |
| CustomerID | Text | Foreign key to Customers |
| Quantity | Whole number | Units purchased |
| Discount | Decimal number | Fractional discount rate, e.g. 0.10 represents 10% |
| Channel | Text | Standardized values: Online, In Store |

## Products

[02_NovaRetail_MasterData.xlsx](../data/02_NovaRetail_MasterData.xlsx), worksheet `Products`. 12 rows.

| Field | Type | Meaning |
| --- | --- | --- |
| ProductID | Text | Unique product key |
| ProductName | Text | Product description |
| Category | Text | Electronics, Home and Living, Office Supplies |
| UnitPrice | Fixed decimal number | Selling price per unit in MYR |
| UnitCost | Fixed decimal number | Cost per unit in MYR |

## Stores

Same master workbook, worksheet `Stores`. 6 rows.

| Field | Type | Meaning |
| --- | --- | --- |
| StoreID | Text | Unique store key |
| StoreName | Text | Store name |
| State | Text | State or federal territory |
| Region | Text | Central, Northern, Southern |

## Customers

[03_NovaRetail_Customers.xlsx](../data/03_NovaRetail_Customers.xlsx), worksheet `Customers`. 60 rows.

| Field | Type | Meaning |
| --- | --- | --- |
| CustomerID | Text | Unique customer key |
| CustomerName | Text | Fictional customer name |
| Segment | Text | Consumer, Corporate, Small Business |

## Model Relationships

| Dimension key | Fact key | Cardinality | Filter direction |
| --- | --- | --- | --- |
| Products[ProductID] | Sales[ProductID] | One to many | Products to Sales |
| Stores[StoreID] | Sales[StoreID] | One to many | Stores to Sales |
| Customers[CustomerID] | Sales[CustomerID] | One to many | Customers to Sales |

A dedicated Date table covering the full 2025 calendar year is recommended as an additional dimension connected to Sales[OrderDate].
