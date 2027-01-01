# Retail sales and profitability

[Open the interactive dashboard](https://umesh-retail-analytics-voice-gst-billing-system.vercel.app/)

Which categories contribute most to gross profit? I analyzed 2,400 simulated orders across four regions and eight products in 2026.

| Category | Net sales share | Gross profit share | Gross margin |
|---|---:|---:|---:|
| Displays | 61.6% | 29.5% | 8.5% |
| Storage | 22.5% | 34.4% | 27.0% |
| Audio | 12.9% | 26.5% | 36.5% |
| Accessories | 3.0% | 9.5% | 57.3% |

Storage contributed the most gross profit despite much lower sales than displays. At the observed volumes, displays would have earned a 22.1% margin at list prices. Discounts brought that down to 8.5%. I would review discounts by SKU before testing price changes.

## Explore the analysis

- Open Dashboard.html locally or use the live link above. Select a region or category to update the results.
- Join Orders.csv to Products.csv on SKU. Net sales equal units × price × (1 − discount percentage / 100). Subtract units × cost to get gross profit. Divide total gross profit by total net sales for gross margin.
- See [setup instructions](README.txt) for Power BI, DAX and Excel. Desktop refresh and PivotTable validation are pending.

All amounts are in INR. The data is simulated and cannot predict how customers would respond to price changes.
