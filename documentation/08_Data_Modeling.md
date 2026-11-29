# Stage 3: Data Modeling

In Model view create active one-to-many relationships, single direction from dimension to fact: Products[ProductID] to Sales[ProductID], Stores[StoreID] to Sales[StoreID], Customers[CustomerID] to Sales[CustomerID]. Verify automatic relationships and remove unintended ones. Do not connect dimensions to each other.

Create a calculated table using Modeling > New table:

```dax
Date =
ADDCOLUMNS(
    CALENDAR(DATE(YEAR(MIN(Sales[OrderDate])), 1, 1), DATE(YEAR(MAX(Sales[OrderDate])), 12, 31)),
    "Year", YEAR([Date]),
    "Month", FORMAT([Date], "MMM"),
    "Month Number", MONTH([Date]),
    "Year Month", FORMAT([Date], "yyyy-MM"),
    "Year Month Sort", YEAR([Date]) * 100 + MONTH([Date]),
    "Quarter", "Q" & QUARTER([Date])
)
```

Mark Date as a date table using Date[Date], relate Date[Date] (1) to Sales[OrderDate] (*), active single direction. Sort Month by Month Number and Year Month by Year Month Sort. Use Date fields for all date axes and slicers. The calendar contains 365 days in 2025.
