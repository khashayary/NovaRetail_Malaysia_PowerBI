# Stage 2: Power Query

Remove fully null rows, remove exact duplicate records across all columns, trim four ID columns, standardize Channel with trim and proper case, replace null Discount with zero, then set types. The raw data has 366 rows; 365 remain after blank removal and 360 after deduplication. Verify 360 unique transaction IDs and two channels (Online 127, In Store 233). Do not modify the Excel sources.

## Sales M code

```powerquery
let
    Source = Excel.Workbook(File.Contents(DataFolder & "\01_NovaRetail_Sales.xlsx"), null, true),
    Sheet = Source{[Item="Sales", Kind="Sheet"]}[Data],
    Headers = Table.PromoteHeaders(Sheet, [PromoteAllScalars=true]),
    NonBlank = Table.SelectRows(Headers, each List.NonNullCount(Record.FieldValues(_)) > 0),
    Unique = Table.Distinct(NonBlank),
    Trimmed = Table.TransformColumns(Unique, {{"TransactionID", Text.Trim, type text}, {"ProductID", Text.Trim, type text}, {"StoreID", Text.Trim, type text}, {"CustomerID", Text.Trim, type text}}),
    Channels = Table.TransformColumns(Trimmed, {{"Channel", each Text.Proper(Text.Trim(_)), type text}}),
    Discounts = Table.ReplaceValue(Channels, null, 0, Replacer.ReplaceValue, {"Discount"}),
    Types = Table.TransformColumnTypes(Discounts, {{"TransactionID", type text}, {"OrderDate", type date}, {"ProductID", type text}, {"StoreID", type text}, {"CustomerID", type text}, {"Quantity", Int64.Type}, {"Discount", type number}, {"Channel", type text}})
in
    Types
```

For Products, Stores and Customers use the corresponding workbook and worksheet, promote headers, set all ID and descriptive columns to Text, and set UnitPrice and UnitCost to Fixed Decimal Number. Confirm unique dimension keys, no null keys, positive quantities, discounts between zero and one, and no unmatched keys using left anti merges in temporary queries (disable load or delete those checks afterward). Select Close & Apply.
