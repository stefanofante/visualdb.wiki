# DBVisual user guide

[DBVisual 1.2.5.0 for Windows and macOS](https://github.com/stefanofante/visualdb/releases/tag/v1.2.5.0) · [What changed](https://github.com/stefanofante/visualdb/blob/v1.2.5.0/CHANGELOG.md)

## Choose a task

| Guide | What to check |
| --- | --- |
| [1. Open an existing database](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) | Open a table and check which database will receive your edits. |
| [2. Import sales from a CSV file](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) | Create a SQLite file and import two sales with an editable primary key. |
| [3. Edit and report on the same sales](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) | Save a quantity in a sheet, edit another in a form and find both changes in a report. |
| [4. Trace revenue to individual sales](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area) | Find the sale behind the North share of January revenue. |
| [5. Calculate the effect of a discount](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook) | Calculate how many more lamps you need to sell at a lower price. |
| [6. Check an optical measurement](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements) | Find the reading excluded from the mean and publish a spectrum from Python. |
| [7. Use the assistant and connect an MCP client](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP) | Review the data in a request and limit what a client can read. |
| [8. Share a record form](https://github.com/stefanofante/visualdb/wiki/Share-a-record-form) | Choose which records a recipient can edit and when access ends. |

## Which database to use

**For your own data**, choose **Open database** on Home for a SQLite or DuckDB file, or **Connect to server** for a server profile. Both desktop editions include Python.

**For the import and editing guides**, [download training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv) and use a separate file named `training.sqlite`. In the editing exercise, you will change two quantities in that file.

**For sales, notebooks and measurements**, choose **Home → Open demo database** in the standard edition. DBVisual creates a personal copy the first time and keeps your changes. The guide uses the original values in the 1.2.5.0 sample. If yours differ, check the selected dates, filters and saved edits. Earlier copies can contain fewer sales.

[![Demo index with links to the source rows, analyses and notebooks](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/demo-chooser.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/demo-chooser.png)

## Find a command

Open **Help** in the top bar for the offline manual. In a narrow window, expand **Guide topics**. **Back to app** returns to the editor. **Online user guide** opens this Wiki in a browser.

[Installation instructions](https://github.com/stefanofante/visualdb/blob/v1.2.5.0/README.md) · [MCP guide](https://github.com/stefanofante/visualdb/blob/v1.2.5.0/docs/mcp.md)
