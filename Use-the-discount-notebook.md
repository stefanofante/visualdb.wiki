# 5. Use the discount notebook

[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)

**Question:** if I offer a discount, how many extra units must I sell to keep the same gross margin?

**Before you start:** use the fresh January demo sales, not `training_sales`. The period contains **10 units** of Desk lamp in total, sold at **50 EUR** each, with production unit cost **30 EUR**. Current revenue is **500 EUR**, production cost **300 EUR**, and gross margin **200 EUR**. Purchase spending is separate and is not subtracted again.

## 1. Open the notebook from Home

Choose **Home → Open demo database**. Find **Discount impact — Python notebook** and click **Open notebook**. The notebook is named **Discount impact**, with input **Report “Sales notebook input”**. Opening it executes no cell.

[![Sample database entry for the Discount impact notebook](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-open-notebook.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-open-notebook.png)

The first Python cell contains the choices. Keep this period and area for the worked example:

```python
discount = 0.10
period_start = "2026-01-01"
period_end = "2026-01-31"
sales_area = "All"
```

The discount is a fraction: **0.10 means 10%**. The following cells read sales, calculate results and publish the outputs. To reproduce a clean run, click **Restart kernel**, confirm **Restart kernel** if asked, wait for **Kernel: idle**, then click **Run all**. Restart clears variables, not the cell text. Do not run only the calculation cell before the choices cell.

[![Notebook toolbar with Run all and the initial parameter cell](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-notebook-run-all.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-notebook-run-all.png)

## Run the right cells

The number on the left identifies the position of a cell. The number in brackets shows when it ran in this kernel. Select the calculation and use **Run through this cell** to run its inputs first. **Run from this cell** uses the inputs already in memory. After changing the discount, use **Run all**. If the calculation is out of date, publishing stops. The January totals after discount are EUR 450 revenue and EUR 150 margin at 10%, then EUR 400 and EUR 100 at 20%.

Use **Shift+Enter** to run and advance, **Ctrl+Enter** to stay or **Alt+Enter** to insert a new cell. **Ctrl+Space** completes variable names and `dbv` calls. Inspect the active variables and fields from the toolbar. Undo and redo cover structural edits. If you close before saving, reopen the notebook and review the local code draft before running it.

Expand the output to browse published rows in groups of 200 or drag the lower edge of a chart to resize it. An ordinary table preview shows up to 200 rows. A publication can hold 50,000 rows. Save after execution finishes to retain the results. A failed or interrupted cell discards its pending publications.

## Reuse a calculation

Link a saved table to a report and create a dashboard from the report. Choose a published scalar in the formula editor of a sheet. If the source rows change, return to the producing cell and recalculate before refreshing the consumer. Authorized MCP reads check the same saved result and return the total row count and a partial-response flag.

For ACUSTICA, choose the Python action beside a saved input or result. On a workbook source tab, search by cell address or formula and open its coordinates, values and formulas in a notebook. Check the source name and scope before running the first cell.

## 2. Check the 10% result

Wait for **Kernel: idle** and scroll below the publishing cell. Find **Published: Discount impact by product**. The table names its notebook and producing cell. The first columns show the existing sales and discounted margin:

[![10 percent result: quantity 10, revenue 500, cost 300 and original margin 200](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-table.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-table.png)

Scroll that table horizontally to **required_total_units**, **additional_units** and **status**. They should read **14**, **4** and **Recoverable**.

[![10 percent result columns showing 14 total units and 4 additional units](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-table-results.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-table-results.png)

The published chart **Additional units needed to maintain gross margin** has a horizontal Desk lamp bar of **4**. Its title identifies **discount 10%**, **2026-01-01 to 2026-01-31** and **area All**.

[![Horizontal chart showing 4 additional units for a 10 percent discount](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-chart.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-10-chart.png)

The arithmetic is: discounted unit price **45 EUR**, unit margin **45 − 30 = 15 EUR**, required quantity **ceil(200 / 15) = 14**, and additional quantity **14 − 10 = 4**. At the original 10-unit quantity, discounted revenue is 450 EUR and discounted margin is 150 EUR.

## 3. Change the discount to 20% and rerun

Return to the first Python cell. Change only `discount = 0.10` to `discount = 0.20`; keep the two dates and `sales_area = "All"` unchanged. The edit alone does not recalculate existing outputs.

[![Editable first cell changed to discount 0.20](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-parameter.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-parameter.png)

Click **Run all** again and wait for **Kernel: idle**. The new table must show discounted revenue **400 EUR**, discounted margin **100 EUR** and discounted unit margin **10 EUR**.

[![20 percent table showing discounted revenue 400 and unit margin 10](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-table.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-table.png)

Scroll right: **required_total_units = 20** and **additional_units = 10**, with **discount_percent = 20**, the same period and **sales_area = All**.

[![20 percent result columns showing 20 total units and 10 additional units](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-table-results.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-table-results.png)

The bar now reaches **10**, and the chart title says **discount 20%**.

[![Updated horizontal chart showing 10 additional units at 20 percent](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-chart.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-chart.png)

Check: discounted unit price **40 EUR**, unit margin **40 − 30 = 10 EUR**, total quantity **ceil(200 / 10) = 20**, extra quantity **20 − 10 = 10**.

## 4. Identify the inputs and producing cell

Click the Desk lamp bar. **Chart value details** identifies the notebook, producing cell and published result. The linked **Input result rows** show the January sales with **sale_id 1 and 2**, their dates/areas, **quantity**, **unit_price_eur** and **production_unit_cost_eur**. The output also publishes **Sales rows used — ...**. Close the dialog when finished.

[![Notebook chart detail with the output row and linked input sales](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-lineage.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/05-discount-20-lineage.png)

The input report covers all sales. The period and area you chose determine which ones enter the calculation. The January result links only sales 1 and 2.

**Interpretation:** additional units are assumed to have the same quantity-weighted discounted price and average production cost as the selected product/period. This is a scenario, not a demand forecast. Products already losing money are identified separately. A positive original margin with zero or negative discounted unit margin is labeled **Margin cannot be recovered by increasing volume**; no misleading zero bar is drawn.

Use **Save** to keep your edited notebook, if desired. The revenue pie remains available separately through **Home → Open demo database → Sales, costs and margins → Open analysis**. The notebook does not change the underlying sale quantities or prices.

## Try two products with the same name

In a fresh demo, set the start and end dates to `2026-04-01` and `2026-04-30`. Choose `North` and `discount = 0.10`. Run all cells. For product 102, ten units at EUR 100 give EUR 900 after the discount. Production costs EUR 600. The EUR 300 margin is 33.33% of the discounted revenue.

Select `All` and run again. Product 101 has the same name and zero revenue. Its margin percentage is undefined. Check the distinct identifiers and the input rows. Link **Discounted revenue** to a report or use **Discounted margin** as a scalar in a sheet formula.


[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)
