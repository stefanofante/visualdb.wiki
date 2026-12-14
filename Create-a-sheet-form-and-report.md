# 3. Create a sheet, form and report

[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) · [Next](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)

**Goal:** use the same `training_sales` table through three saved views. A sheet and form can change records; a report reads them.

**Start:** finish [path 2](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV). There must be two rows with quantities **6** (North) and **4** (South). The following edits are intentional and affect only the separate `training.sqlite` database.

## 1. Create a sheet and change a quantity

Open **training.sqlite**. Choose **+** beside **Sheets** in the explorer. Enter:

- **Sheet name:** `Training sales sheet`
- **...or new application:** `Training` (or select **Training** in **Application** if it already exists)
- **Connection:** `training.sqlite`
- **Main table:** `training_sales`
- **Columns:** keep all columns selected
- **Related tables (read-only):** leave empty

The table/column controls appear after the connection schema loads. Click **Save**, then **Open** on the new sheet's card.

[![New sheet with the training connection, training_sales table and all columns](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-sheet.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-sheet.png)

In the row where **sale_id = 1** and **sales_area = North**, double-click **quantity**, replace **6** with **8**, and press **Enter**. Click **Save**. In **Review pending changes**, check that quantity changes from 6 to 8, then click **Save changes**.

[![Review pending changes for the North quantity changing from 6 to 8](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-sheet-review.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-sheet-review.png)

Wait for **Changes saved.** The grid should now show North quantity **8**. An edit in a cell is a draft until the review is saved.

[![Saved sheet showing the updated North quantity](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-sheet-saved.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-sheet-saved.png)

## 2. Create a form and edit the second record

Choose **+** beside **Forms** in the explorer. Enter **Form name = Training sales form**. Use **Application = Training** (the screenshots enter the same name in **...or new application**), **Connection = training.sqlite**, **Main table = training_sales** and keep all **Columns**. Leave related tables empty. Click **Save**, then **Open**.

[![New form using the same training_sales table](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-form.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-form.png)

The form starts at **Record 1 of 2**. Click the right-arrow **Next record** control to reach **Record 2 of 2**. Confirm **sales_area = South**, change **quantity** from **4** to **5**, then click **Save**.

[![Second form record with South quantity edited to 5](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-form-edit.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-form-edit.png)

In **Review pending changes**, confirm the correct record and click **Save changes**. Wait for **Changes saved.** This writes the same table used by the sheet; it does not create a separate form-specific copy of the sales.

## 3. Create a report and find the changed row

Choose **+** beside **Reports** in the explorer. Enter **Report name = Training sales report**, choose application **Training**, and leave **Query builder** selected. Set **Connection = training.sqlite**, **Main table = training_sales**, keep all **Columns**, and leave **Related tables** empty. Click **Save**, then **Open**.

[![New report in Query builder mode using the same table and columns](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-report.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-new-report.png)

The report loads automatically and says **2 rows loaded.** Type `South` in **Search in the report...**. The visible grid narrows to row **sale_id = 2**, quantity **5**. The load status still counts the two loaded database rows; searching changes the rows displayed. Clear the search with its **Clear** control to show both records again.

[![Report filtered to South with the quantity saved in the form](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-report-filter.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/03-report-filter.png)

**Verified result:** the shared SQLite table contains North quantity **8** and South quantity **5**. The report displays the saved form change. Use **Load data** to reread after changes made in another open view. Report cells are read-only.

The original **DBVisual Demo** was not changed. Continue with its revenue chart in [path 4](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area).


[Home](https://github.com/stefanofante/visualdb/wiki) · [Previous](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) · [Next](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area)
