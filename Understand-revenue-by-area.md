# 4. Trace revenue to individual sales

[Italiano](https://github.com/stefanofante/visualdb/wiki/Ricavi-per-area)

The North slice accounts for 60% of January revenue. You can trace the €300 behind it to a single sale.

## Select January in the demo database

1. Choose **Home → Open demo database**. Under **Sales, costs and margins**, choose **Open analysis**. The chart uses the demo sales, so the changes in `training.sqlite` have no effect here.
2. Set **Period start** to `2026-01-01` and **Period end** to `2026-01-31`. Choose **Apply filters**.
3. In **Revenue by sales area**, check that **All filtered rows** covers two rows. Clear any search or column filters if you see fewer. **Expand analysis** gives the chart more room.

[![January revenue by sales area with North at 60% and South at 40%](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-january.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-january.png)

The formula `quantity * unit_price_eur` gives revenue for each sale. The chart adds those amounts by `sales_area`. Choose **Show chart data** to see the amounts and shares behind the labels.

| Area | Calculation | Revenue | Share of €500 |
| --- | --- | ---: | ---: |
| North | 6 × €50 | €300 | 0.6 = 60% |
| South | 4 × €50 | €200 | 0.4 = 40% |

## Find the sale behind North

Close the data table and select the **North** slice. **Chart value details** lists one contributing record. Look for `sale_id` 1, dated January 10. Scroll across the row to compare quantity, price and calculated revenue.

[![The North slice comes from six lamps sold on January 10](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-north.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/revenue-north.png)

Choose **Locate \[1\] in source** to select the sale in the sheet. Close the dialog and choose **Restore layout** if the chart fills the page. If DBVisual cannot trace a query or notebook result to a database key, the details show the contributing result rows.

## Try a different quantity without saving it

Change the North quantity from **6** to **8** and press **Enter**. In **Preview**, North rises to **€400**, South stays at €200 and the total becomes **€600**. Choose **Discard edits** and confirm. Check that the total returns to €500 before you [try the discount notebook](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook).

The analysis checks for external changes every 10 seconds by default. In **Analysis settings**, set **Reread every (s)** to zero to stop automatic checks. If you see **Stale**, the last read failed. The chart still shows the previous result.

## Check the margin for the same period

In the demo index, choose **Open form: Sales and margins** and select the same dates and all areas. Ten lamps at a production cost of €30 each cost €300. Gross margin is €500 − €300 = **€200**, or **40%** of revenue.

For a grouped report with a margin percentage column, choose **Grouping and subtotals → Ratio of sums (%)**. Select the percentage column, use gross margin as **Numerator** and revenue as **Denominator**. DBVisual divides the totals for each group. A missing or zero revenue total leaves the percentage blank.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Edit and report on the same sales](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) | [Next · Calculate the effect of a discount](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook)
