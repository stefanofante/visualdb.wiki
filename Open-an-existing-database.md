# 1. Open an existing database

[Italiano](https://github.com/stefanofante/visualdb/wiki/Aprire-un-database)

## Open a file or connect to a server

1. On **Home**, choose **Open database** for an existing SQLite or DuckDB file. Extract ZIP archives first. In web mode, enter the path on the computer running DBVisual.
2. Select the database type and enter a passphrase if prompted. For an encrypted SQLite file, choose **SQLite encrypted (SQLCipher)**. It requires the optional SQLCipher driver.
3. Check the name in the header. If two files have the same name, open **Properties** and compare their folders. Renaming an alias changes the display name only.

For a server, choose **Connect to server**. Select the database type, enter the connection details and use **Test** before **Save**. SQL Server needs a compatible ODBC driver on this computer.

The desktop window also accepts a dropped database file when the operating system supplies its full path. From a terminal, use `dbvisual "Sales.db"`. Run `dbvisual --register-open-with` once to add DBVisual to **Open With** and keep your current default app.

If you moved a file, close it in all windows and use **Edit connection** to locate the original. Open a replacement or restored copy separately so that it has its own definitions and permissions.

## Find a table

To try the next steps with sample data, choose **Home → Open demo database**, then close the example index. Reopen **DBVisual Demo** from Home on later visits.

1. In **Database**, choose **Data**. Use **Search objects** or **Show more** to find a table or view.
2. Choose **Open** beside the table. The rows open in a tab. Views and tables without a primary key are read-only.
3. In the demo, open `sale`. The original 1.2.5.0 database contains ten sales. The two January sales are six desk lamps in North and four in South.

[![The sale tab with ten demo records, including the two January sales](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sale-table.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sale-table.png)

Use **Structure** to inspect columns and keys. **Relationships** shows how foreign keys connect tables. To keep a particular set of columns or filters, [create a named sheet](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report).

## Switch or close databases

Open another database from the header or return to Home. Each tab keeps its own database. Check the tab and the location before saving.

- **Close database** closes that database’s tabs. Choose **Cancel** if you need to save edits first.
- **Remove from recent** removes an entry from the recent list and keeps its connection.
- **Remove saved connection** deletes the stored credentials and leaves the associated definitions without a connection. The database file stays on disk.

Turn on **Settings → Restore tabs at startup** to reopen compatible tabs. Save your changes before quitting. Restored tabs read current data.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Next · Import sales from a CSV file](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV)
