# Seven Stage Project Workflow

## Stage 01: Import Data

Download the source workbooks from [data](../data/). In Power BI Desktop use Get Data > Excel Workbook. Select Sales, Products, Stores and Customers, and choose Transform Data. Keep the original files unchanged.

## Stage 02: Data Preparation

In Power Query remove the completely blank row, remove exact duplicate rows, trim text identifiers, standardize Channel to Online or In Store, replace null Discount with zero and set the data types. Validate transaction uniqueness and foreign keys. Expected Sales count: 360. Apply changes.

## Stage 03: Data Modeling

Create active one to many relationships from Products, Stores and Customers to Sales, using their corresponding ID columns. Use single direction filtering from each dimension. Add a dedicated Date table for monthly trends and connect its Date column to Sales[OrderDate]. Check unique dimension keys and unmatched transaction keys.

## Stage 04: DAX Calculations

Create Total Sales, Total Cost, Gross Profit, Profit Margin, Total Orders, Units Sold and Average Order Value measures. Use row iteration and related product prices for transaction calculations. Verify unfiltered values against the [business requirements](03_Business_Requirements.md).

## Stage 05: Data Visualization

Build Executive Sales Overview, Product and Category Analysis, and Regional and Customer Insights using KPI cards, charts, matrices and slicers. Use the original NovaRetail logo and consistent visual styling.

## Stage 06: Page Navigation

Add a page navigator to all three pages, verify navigation and ensure filters and interactions behave as intended. If synchronizing slicers, verify the intended scope across report pages.

## Stage 07: Testing and Validation

Compare unfiltered KPIs against the benchmarks. Test date, region, product, channel and customer segment filtering; verify navigation; check titles and formatting. Save the completed PBIX and document how users can change their source file paths and refresh. Reopen the file and test it before sharing.

## Deliverables

* Completed PBIX file in [powerbi](../powerbi/).
* Dashboard previews and model diagram in [images](../images/).
* One comprehensive YouTube tutorial with chapter timestamps in [videos](../videos/).
* Updated project README and technical implementation guides.
