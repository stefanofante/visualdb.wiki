# 3. Edit and report on the same sales

[Italiano](https://github.com/stefanofante/visualdb/wiki/Foglio-maschera-e-report)

Open `training.sqlite` from the [CSV import](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV). In this exercise you will change two quantities in `training_sales`. The sheet, form and report all use that table. The separate demo database keeps its original sales.

## Change the North sale in a sheet

1. Choose **+** beside **Sheets** in the explorer. Name the sheet `Training sales sheet` and create an application named `Training`, or select it if it already exists.
2. Select the connection for `training.sqlite` and the main table `training_sales`. Keep all eight columns and leave related tables empty. Choose **Save**, then **Open**.
3. Find `sale_id` 1 in North. Double-click `quantity`, replace **6** with **8** and press **Enter**.
4. Choose **Save**. In **Review pending changes**, check the key and the change from 6 to 8. Choose **Save changes** to write the row or **Keep editing** to return to the grid.

[![Review for sale 1 showing the quantity change from 6 to 8](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-review.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-review.png)

Press **F8** to find the next invalid value. If another user has saved the same row, compare the original, your edit and the current value before choosing **Apply choices and retry**.

## Change the South sale in a form

1. Choose **+** beside **Forms**. Name the form `Training sales form` and select **Record editor**.
2. Select **Training**, the same connection and `training_sales`. Keep all columns and leave related tables empty. Choose **Save**, then **Open**.
3. Use the record arrows to find `sale_id` 2 in South. Change `quantity` from **4** to **5**.
4. Choose **Save**, check the record in the review and choose **Save changes**.

To change the arrangement of fields, open **Edit layout → Generate layout**. Preview the selected fields and lookups, then choose **Use this layout** to put them in the draft. You can undo moves and resize fields before choosing **Save layout**.

## Check both edits in a report

Choose **+** beside **Reports** and name the report `Training sales report`. Select **Training** and **Query builder**. Choose the same connection, table and columns. Save and open the report.

Enter `South` in **Search in the report...**. The grid shows sale 2 with quantity **5**. The load count stays at two because search filters the rows already in memory. Clear the search to see both sales. If the report was open during the edits, choose **Load data** to read the saved values.

## Total the quantities

Open **Grouping and subtotals**. Set **Group by (levels)** to `sales_area`, **Subtotal field** to `quantity` and **Aggregate** to `sum`. Choose **Apply grouping**.

| Area | Lamps sold |
| --- | ---: |
| North | 8 |
| South | 5 |
| **Grand total** | **13** |

[![Report grouped by sales area with subtotals of 8 and 5 and a grand total of 13](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-totals.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-totals.png)

Choose **Views** to save this grouping or **Clear** to return to the detail rows. Grouped CSV, HTML and Excel reports include subtotals and the grand total. Sheet exports contain the detail rows on the loaded page.

When two products share a name, group by their identifier and set **First level label** to the name. Use **Additional key fields** if a combination of columns identifies a group. You can try this with the two April products in the [discount example](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook).

If a report reaches its row limit, subtotals and exports cover only the rows loaded. Narrow the query or raise the limit before using the totals.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Import sales from a CSV file](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) | [Next · Trace revenue to individual sales](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)
