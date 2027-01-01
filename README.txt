RETAIL SALES & PROFITABILITY   |   Umesh Kushwaha
2026 simulated retail transactions, INR. No customer information.

Open Dashboard.html in a browser for an independent interactive preview.
The Power BI report has a separate layout and includes average order value.

POWER BI DESKTOP ON WINDOWS
1. Extract the entire ZIP. Keep both Retail folders beside Retail.pbip.
2. Open Retail.pbip in a recent Power BI Desktop with project support enabled.
3. Select Home > Refresh to load the embedded sample. Check the totals below.
4. Try a region and a category, clear both filters and save a local PBIX copy.

If the project format is incompatible, start a blank report. Choose Get data >
Blank query > Advanced Editor. Replace all code with the contents of Retail.pq.
Name the query Retail and choose Close & Apply. Use Modeling > New measure
once for each expression in Measures.txt. Format Gross margin as percentage.
Use four cards for sales, profit, margin and orders. Add a line chart with
Month and the two monetary measures. Add Region and Category slicers.
Chart gross margin by category and put average order value in a category table.

EXCEL CROSS-CHECK
In a blank workbook with Office Scripts, choose Automate > New Script.
Replace the sample code with ExcelAnalysis.ts and run it once. Save as XLSX.
Check the Review tab for category and region PivotTables. On Orders, select
G2 to inspect the SKU lookup. Change one cost on Products and refresh both
pivots to see profit change while sales stay constant. Undo before comparing.

If Automate is unavailable, import both CSV files separately in Excel. Name
the products table Catalog. Keep Month as text. In the orders table add
Category, Price and Cost with =XLOOKUP([@SKU],Catalog[SKU],Catalog[Category])
and replace the last column reference for Price and Cost. Add Sales with
=[@Units]*[@Price]*(100-[@DiscountPct])/100 and Profit with
=[@Sales]-[@Units]*[@Cost]. Insert two PivotTables using Category or Region
as Rows and Sum of Sales and Sum of Profit as Values.

DATA AND CHECKS
Each order contains one SKU. DiscountPct uses whole percentage points.
The Power BI query and Excel script each embed the same CSV snapshot.
Edits to CSV files do not automatically feed either copy.
2,400 orders | Net sales 30,223,342.50 | Gross profit 5,356,927.50
Gross margin 17.72% = total gross profit divided by total net sales.
Sales exclude taxes. Gross profit deducts product cost only.
Displays supplied 61.6% of sales and 29.5% of gross profit. Their margin
was 8.5%. Compare discount bands within each display SKU before recommending
price changes. Simulated demand cannot establish how shoppers would respond.

The source files were generated outside Microsoft Desktop apps. Verify refresh
and both PivotTables before describing the project as completed.
