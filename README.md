# Supplier Delivery Performance and Procurement Analytics

This is an Excel workbook I built to track garment trims and accessories bookings, delivery dates, ordered vs received quantities, and supplier follow up.
## Why I Built This

While learning merchandising and procurement work in garment manufacturing, I noticed how hard it can be to keep track of bookings, expected delivery dates, pending quantities, and approvals across multiple styles and suppliers. I wanted one practical sheet where everything sits together and updates automatically with simple formulas.

## What the Workbook Covers

- Tracking supplier bookings by buyer, MPO (Material Purchase Order),style, color, and item type.
-  Comparing ordered quantity against received quantity and checking remaining balance.
- Spotting open and overdue bookings when deliveries are still pending
- Checking on time vs late deliveries where delivery dates are available
- Reviewing how each supplier is performing overall
- Keeping realistic delivery windows in mind for items like cartons, sewing thread, labels, and packaging
  
## Sheets Inside the File

- **Dashboard:** Shows key counts and totals, order status counts, a breakdown by item category, and two basic charts.
- **Bookings Data:** Main table of 600 booking lines with formulas for balance quantity, fulfilment percentage, late days, and status.
- **Supplier Performance:** Summarises bookings, quantities, fulfilment, completed/late/overdue counts, and on time percentage for each supplier.
<img width="882" height="480" alt="image" src="https://github.com/user-attachments/assets/7acdbf1c-4a37-44f6-aa9c-f6ad883d8504" />

## Workbook Preview

## Tools Used

- Microsoft Excel
- Basic Excel formulas (`IF`, `MAX`, `SUMIF`, `COUNTIF`, `COUNTIFS`)

## Note on the Data

The sheet combines 527 rows from a trims follow up tracker with 73 practice rows added to test schedule, approval, and delivery status logic. No confidential company data is shared here.

## Next Steps

- Clean up a few more edge cases in dates and quantities
- Add simpler views for quick daily supplier follow up
- Try building a similar view in SQL or Power BI later on
