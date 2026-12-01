# 1. Open an existing database

[Home](https://github.com/stefanofante/visualdb/wiki) · [Next](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV)

**Goal:** open a saved database and inspect its rows immediately. No saved sheet is needed.

**Start:** open **Connections** from the side menu. In a new profile there are no saved connections.

## 1. Register the demonstration database

Choose **Sample database** at the bottom of the side menu. Wait for the example chooser. The first use copies the bundled database into your user data folder; this is your editable copy. Click **Close** to return, then open **Connections** if necessary.

[![Sample database chooser with ready-to-open examples](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-sample-database.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-sample-database.png)

You should now see a connection card named **DBVisual Demo**. This path opens that existing SQLite file. **Sample database** does not ask you to create an empty database or to define a sheet.

## 2. Open the saved connection

On the **DBVisual Demo** card, click **Open database**. **Browse schema** is the secondary action for inspecting structure; it does not open the data grid.

[![Connections with the DBVisual Demo card and its Open database action](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-open-database.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-open-database.png)

The **Database (schema)** page opens. The **Open database** selector must read **DBVisual Demo**. Check this name before working with tables, especially if several connections have tables with the same name. The selector also lets you switch saved databases; **Close database** clears the current selection.

[![Database page with DBVisual Demo selected and its table list](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-selected-database.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-selected-database.png)

## 3. View the rows of sale

Scroll to **sale** and click its table name to expand it. Its columns and types appear. Click **View data** inside that table's expansion.

[![Expanded sale table with View data and its column definitions](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-table-view-data.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-table-view-data.png)

A grid opens with the heading **DBVisual Demo · sale**. It shows the actual records, including **sale_id**, **sale_date**, **sales_area**, **product** and **quantity**. Drag the horizontal scrollbar if a column is outside the visible area. The fresh sample contains eight sales; the first two are the January North/South Desk lamp sales.

[![Table rows with the database and table name in the heading](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-sale-rows.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/01-sale-rows.png)

## 4. Return without losing the open database

Click **Database**, the back control above the heading. The Database page still has **DBVisual Demo** selected. You can expand another table without choosing a connection again.

This grid is a temporary view, not a saved item under **Sheet**. To create a named reusable sheet, follow [path 3](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report). Tables without a primary key are read-only; the demo `sale` table has the key `sale_id`.

**Verified result:** the correct demo connection remained selected on return, and **View data** displayed its eight sales.


[Home](https://github.com/stefanofante/visualdb/wiki) · [Next](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV)
