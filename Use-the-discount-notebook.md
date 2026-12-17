# 5. Calculate the effect of a discount

How many extra lamps would you have to sell after a 10% discount to keep January’s €200 gross margin? The demo notebook calculates the answer from the [two January sales](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area).

## Run the January calculation

1. Choose **Home → Open demo database**. Under **Discount impact — Python notebook**, choose **Open notebook**.
2. Check the input above the toolbar. It should be the report **Sales notebook input**. Opening the notebook leaves its four cells idle.
3. Find the first Python cell. The introduction is cell 1, so the settings are in cell 2.

```python
discount = 0.10
period_start = "2026-01-01"
period_end = "2026-01-31"
sales_area = "All"
```

[![Discount impact before execution with the input report, Run all button and January settings](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-start.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-start.png)

Choose **Run all**. Wait for **Kernel: idle** and scroll to **Discount impact by product**. Brackets show the execution order. `[*]` marks the running cell. If execution stops, expand the output of the first failed cell to find the line that caused the error.

## Why the chart shows four extra lamps

At full price, each lamp earns €50 − €30 = €20. Ten lamps earn **€200**. The production cost already accounts for the cost of making each lamp. Supplier purchases are tracked separately.

At a 10% discount, the selling price falls to €45 and the margin to €15 per lamp. Selling 13 lamps earns €195. Selling **14** earns €210, so the smallest whole number that covers €200 is 14. The bar shows the **four additional lamps** needed beyond the original ten.

## Change the discount

Change `discount` in cell 2 to `0.20` and choose **Run all** again. The revenue and margin columns below use the original ten units. The last two columns show how many units it would take to recover €200.

| Discount | Revenue on 10 | Margin on 10 | Total units needed | Extra units |
| --- | ---: | ---: | ---: | ---: |
| 10% | €450 | €150 | 14 | 4 |
| 20% | €400 | €100 | 20 | 10 |
| 40% | €300 | €0 | No solution | No solution |

[![The 20% discount leaves €100 of margin and requires ten extra lamps](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-10.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-10.png)

Select the bar. **Chart value details** shows a single product in the result. The input report contains ten sales across all dates. Only sales **1** and **2** contributed to this January calculation.

[![The product result and the two sales that contributed to it](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-rows.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/discount-rows.png)

Try `discount = 0.40`. The price now equals the €30 unit cost. Each additional sale earns zero, so **Margin cannot be recovered by increasing volume**. The chart omits the bar. The calculation assumes the extra units sell at the same discounted price and have the same unit cost.

## Compare products with the same name

Set the dates to `2026-04-01` and `2026-04-30`, `sales_area = "North"` and `discount = 0.10`. Run all cells. For product **102**, ten lamps bring in €900 after the discount. Production costs €600, leaving **€300**, or **33.33%** of discounted revenue.

Change the area to `"All"` and run again. Product **101** also appears as **Desk lamp**. Its April revenue is zero, so its margin percentage is blank. Use `product_id` to tell the two products apart.

## Find and rerun a cell

- Use **Go to cell** to search by number or first-line text. The numbered button beside an outdated result takes you to the first cell to rerun. Moving there leaves the code idle.
- **Run through this cell** starts at the top and includes the selected cell. **Run from this cell** uses the variables already in memory and continues to the end. Use **Restart and execute all cells** for a fresh calculation.
- **Ctrl+Enter** runs in place. On macOS, **Command+Enter** also works. **Shift+Enter** runs and advances. **Alt+Enter** inserts a Python cell after running. **Ctrl+Space** completes names and `dbv` calls.
- Open **Variables and data** to inspect inputs. **Interrupt** stops a running cell. If it keeps running, restart the kernel.

You can move, duplicate or convert a cell and undo those changes. The cell number marks its current position. The number in brackets records when the code ran. After reordering calculations, rerun their dependencies before using an older output.

## Save and reuse a result

Wait for the publishing cell to finish before saving. An error, interruption or edit to a running cell discards its unfinished results. A table preview shows at most 200 rows. A published table can hold 50,000 rows, in pages of 200.

Under the published table, choose **Save notebook and link to report**. Name and save the report. Choose **Dashboard** to select a field and aggregation. To use a single value such as **Discounted margin** in a sheet formula, choose **Insert a notebook value**. The report reads the saved result without running Python. After changing an input, rerun through the publishing cell and save again.

**Clear outputs** asks for confirmation. Save again to remove results from the file. Variables stay in memory until you restart or close the kernel. If the file changed on disk, export your edits as `.ipynb` before reopening. Recovering a local draft restores the code without running it.

Review imported code before running it. Python has your account’s permissions. This example leaves sales unchanged. A cell that calls `dbv.apply` prepares a proposal. Open **Review write** above the cells, check the table, keys and values, then choose **Write to database** or **Discard**.

## Open workbook data in ACUSTICA

In the 1.2.6.0 source, choose **Home → Open demo database → ACUSTICA**.
In 1.2.5.0, open the separate ACUSTICA application. Choose a workbook and
use the Python action on the calculation page to read the selected input sheet.

To inspect the original workbook, select a source tab and search for a cell
address or formula. The Python action on that tab opens a notebook for the
whole tab. Check the cell coordinates and the selected case before running
the code.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Trace revenue to individual sales](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area) | [Next · Check an optical measurement](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements)
