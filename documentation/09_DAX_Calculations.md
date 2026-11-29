# Stage 4: DAX

Select Modeling > New measure for each formula separately. SUMX evaluates each transaction; RELATED retrieves the product price or cost through the active relationship. DIVIDE safely handles zero denominators.

## Total Sales

```dax
Total Sales = SUMX(Sales, Sales[Quantity] * RELATED(Products[UnitPrice]) * (1 - Sales[Discount]))
```

Expected unfiltered result: RM 252,045.25.

## Total Cost

```dax
Total Cost = SUMX(Sales, Sales[Quantity] * RELATED(Products[UnitCost]))
```

Expected unfiltered result: RM 146,204.00.

## Gross Profit

```dax
Gross Profit = [Total Sales] - [Total Cost]
```

Expected unfiltered result: RM 105,841.25.

## Profit Margin

```dax
Profit Margin = DIVIDE([Gross Profit], [Total Sales])
```

Expected unfiltered result: 41.99%.

## Total Orders

```dax
Total Orders = DISTINCTCOUNT(Sales[TransactionID])
```

Expected unfiltered result: 360.

## Units Sold

```dax
Units Sold = SUM(Sales[Quantity])
```

Expected unfiltered result: 2,052.

## Average Order Value

```dax
Average Order Value = DIVIDE([Total Sales], [Total Orders])
```

Expected unfiltered result: RM 700.13.

Format monetary measures as MYR currency with two decimals, Profit Margin as percentage with two decimals and counts as whole numbers. Optional time intelligence measures (create individually):

```dax
Sales YTD = TOTALYTD([Total Sales], 'Date'[Date])
```
```dax
Sales Previous Month = CALCULATE([Total Sales], DATEADD('Date'[Date], -1, MONTH))
```
```dax
Sales MoM % =
VAR PreviousSales = [Sales Previous Month]
RETURN IF(NOT ISBLANK(PreviousSales), DIVIDE([Total Sales] - PreviousSales, PreviousSales))
```
Use Year Month on the visual axis. January has no prior month in this dataset; no meaningful YoY comparison is supported.
