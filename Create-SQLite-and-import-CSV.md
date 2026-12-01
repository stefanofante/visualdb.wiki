# 2. Create SQLite and import CSV

[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) · [Next](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report)

**Goal:** create a separate SQLite database and import a small CSV with an editable primary key.

**Before you start:** create a writable folder such as `C:\DBVisualGuide`. [Download training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv). If your browser displays CSV text, use **Save as** or **Save link as** and retain the `.csv` extension. The file is UTF-8, uses commas between columns, a point for decimals and year-month-day dates.

```csv
sale_id,sale_date,sales_area,product,category,quantity,unit_price_eur,production_unit_cost_eur
1,2026-01-10,North,Desk lamp,Lighting,6,50.00,30.00
2,2026-01-12,South,Desk lamp,Lighting,4,50.00,30.00
```

## 1. Create SQLite

In **Connections**, click **Create database**. Set **Database type** to **SQLite**, **File name** to `training.sqlite` and **Folder** to `C:\DBVisualGuide` (or your own writable folder). Click **Create**. Choose an unused filename; DBVisual does not overwrite an existing database.

[![Create database dialog set to SQLite with a non-personal training path](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-create-sqlite.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-create-sqlite.png)

A saved connection named **training** appears, derived from the filename. On its card, click **Open database**. Confirm that **Open database** reads **training**. The empty database immediately offers **Create table** and **Import CSV**.

[![Empty training database with Import CSV and Create table available](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-empty-database.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-empty-database.png)

## 2. Read the preview before importing

Click **Import CSV**. Enter `training_sales` in **New table name** and upload `training-sales.csv` with the upload control.

Under **How the file is written**, confirm **Column delimiter = Comma (,)**, **Decimal separator = Point (12.50)**, **Dates = Year-month-day** and **Times = 24 hours (13:30)**. The preview should show:

| Column(s) | Will be stored as |
| --- | --- |
| sale_id, quantity | Whole number |
| sale_date | Date |
| sales_area, product, category | Text |
| unit_price_eur, production_unit_cost_eur | Decimal number |

Compare **As written in the file** with **As it will be stored**. Leave **Keep as text** empty for this file. **Primary key** should be **sale_id**; select it if necessary. The note must say **2 rows**. A key allows sheet/form editing; **No key (browse only)** deliberately creates a read-only table view.

[![CSV preview showing inferred types, original and stored values, and sale_id as Primary key](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-csv-preview.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-csv-preview.png)

## 3. Review and execute

Click **Review DDL**. In **Review and execute**, confirm the SQL creates `training_sales`, with `sale_id` as **PRIMARY KEY**. Click **Execute**. This creates and loads the table; merely uploading a file does not create it.

[![Review and execute dialog with the SQLite table definition](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-review-ddl.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-review-ddl.png)

Wait for **Table training_sales created and loaded.** Expand **training_sales** and click **View data**.

[![Imported North and South rows in training_sales](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-imported-rows.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/02-imported-rows.png)

**Check:** row 1 is North, quantity **6**, unit price **50**; row 2 is South, quantity **4**, unit price **50**. Both have production unit cost **30**. The imported database values were read back and checked, not just inferred from the preview.

Continue with [path 3](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) using this same connection and table. If repeating the import, use another table/database name; this procedure does not replace existing tables.


[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) · [Next](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report)
