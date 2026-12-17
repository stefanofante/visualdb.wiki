# 2. Import sales from a CSV file

[Italiano](https://github.com/stefanofante/visualdb/wiki/Importare-un-CSV)

[Download training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv). If the browser displays the rows, use **Save as** and keep the `.csv` extension. The file contains two sales of desk lamps. It uses UTF-8 and has column names in the first row.

## Create the database

1. On **Home**, choose **Create database** and select **SQLite**.
2. Enter `training` as the file name. Choose a folder where you can save files and select **Create**. DBVisual adds the extension.
3. Check that the open database is `training.sqlite`. If that file already exists, choose another name and use it throughout this guide.

## Check the import

In **Database**, choose **Import CSV**. Enter `training_sales` in **New table name** and upload `training-sales.csv`. Under **How the file is written**, select **Comma** for the column delimiter, **Point** for the decimal separator and **Year-month-day** for dates.

Compare **As written in the file** with **As it will be stored**. The preview should show two rows and eight columns.

| Fields | Type | First sale |
| --- | --- | --- |
| `sale_id`, `quantity` | Whole number | 1 and 6 |
| `sale_date` | Date | 2026-01-10 |
| `sales_area`, `product`, `category` | Text | North, Desk lamp, Lighting |
| `unit_price_eur`, `production_unit_cost_eur` | Decimal number | 50.00 and 30.00 |

Choose `sale_id` as the **Primary key** so you can edit each sale later. **No key (browse only)** leaves the table read-only in the editor.

[![CSV preview showing both sales and sale_id as the primary key](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-csv.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-csv.png)

In your own files, check codes and dates before importing. DBVisual keeps codes such as `00123` as text. Use **Keep as text** for other columns whose original spelling matters. SQLite also proposes text if it cannot preserve a decimal exactly. A primary key needs a distinct, nonempty value in every row after conversion.

## Create the table and read the rows

1. Choose **Review DDL**. Check that the SQL creates `training_sales` and gives `sale_id` the `PRIMARY KEY` constraint.
2. Choose **Execute** to create and load the table. If you choose **Stop** during loading, DBVisual cancels the import and leaves no new table.
3. In **Data**, choose **Open** beside `training_sales`. You should see six lamps sold in North and four in South. Both sales have a unit price of €50 and a production cost of €30 per lamp.

[![SQL for the training_sales table before execution](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-create.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sales-create.png)

Keep this file open for the [sheet, form and report exercise](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report). To repeat the import in the same file, use a new table name.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Open an existing database](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) | [Next · Edit and report on the same sales](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report)
