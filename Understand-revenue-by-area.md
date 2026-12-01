# 4. Understand revenue by sales area

[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) · [Next](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook)

**Question:** where did the January revenue come from, and which records produced a slice?

**Before you start:** use the unmodified **DBVisual Demo**, not the edited `training` table from path 3. January 2026 contains two Desk lamp sales: North quantity 6 and South quantity 4, both priced at 50 EUR.

## 1. Open the ready-made revenue analysis

Choose **Sample database** from the side menu. Find **Sales, costs and margins** and click its **Open analysis** button. Confirm **Period start = 2026-01-01** and **Period end = 2026-01-31** above the grid. If you change either, click **Apply filters**. These dates select sales by `sale_date`.

The analysis is **Revenue by sales area**. Click **Expand analysis** for a larger chart; **Restore layout** brings the grid back. The source/category/value context is separate from the customizable chart title.

[![Revenue by sales area with North 300 EUR, South 200 EUR and total 500 EUR](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-revenue-pie.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-revenue-pie.png)

Read the result:

| Area | Revenue | Share of selected-period revenue |
| --- | ---: | ---: |
| North | 300 EUR | 60% |
| South | 200 EUR | 40% |
| **Total / denominator** | **500 EUR** | **100%** |

The category is the actual column **sales_area**. The plotted value is **sum(revenue_eur)**, where **revenue_eur = quantity * unit_price_eur**. **100% = 500 EUR** is the denominator of the slice percentages, not the number of sales or quantities sold.

## 2. See the values actually drawn

Click **Show chart data**. The **Chart data** dialog lists the plotted categories, amounts, shares and the source context. North's share is **0.6**, equivalent to **60%**; South's is 0.4. Click **Close**.

[![Chart data dialog with the actual North and South plotted values](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-chart-data.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-chart-data.png)

## 3. Trace the North slice to its sale

Click inside the **North** slice. **Chart value details** opens. Read the source, operation, valid contribution count, formulas and the table of contributing records.

[![North slice detail with source key, quantity 6, unit price 50 and revenue 300](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-north-contributors.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/04-north-contributors.png)

The key is **Record [1]**, with **sale_id = 1**, **sale_date = 2026-01-10**, **sales_area = North**, **product = Desk lamp**, **quantity = 6**, **unit_price_eur = 50.00** and **revenue_eur = 300**. Scroll the detail table horizontally to see columns beyond the right edge. The formula shown above it names the actual source columns, even if a legend is renamed.

Recalculate the contribution: **6 × 50 EUR = 300 EUR**. There is one contributing North sale in this period, so its sum equals the **300 EUR** slice. The two area totals sum to **500 EUR**. These values were also checked against the actual SQLite sales rows.

**Locate [1] in source** selects the keyed row in the source grid; after **Close**, use **Restore layout** if the chart is expanded. **Series settings** opens graphical settings separately from the contributor data. A SQL/notebook result without a verifiable database link describes its result rows instead of inventing source-table links.

Do not change the demo quantities if you want to reproduce the notebook's +4/+10 results next. The optional training edits in path 3 are deliberately separate.


[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) · [Next](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook)
