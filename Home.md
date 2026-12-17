# DBVisual user guide

[DBVisual 1.2.5.0 · 15 December 2026](https://github.com/stefanofante/visualdb/releases/tag/v1.2.5.0) · [What changed](https://github.com/stefanofante/visualdb/blob/v1.2.5.0/CHANGELOG.md)

## Download DBVisual 1.2.5.0

| Edition | Download | Bytes |
| --- | --- | ---: |
| Standard | [Windows x64 (.exe)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-1.2.5.0-Windows-x64-Setup.exe) | 356660100 |
| Standard | [macOS ARM64 (.dmg)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-1.2.5.0-macOS-arm64.dmg) | 84347752 |
| ACUSTICA | [Windows x64 (.exe)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-ACUSTICA-1.2.5.0-Windows-x64-Setup.exe) | 357679711 |
| ACUSTICA | [macOS ARM64 (.dmg)](https://github.com/stefanofante/visualdb/releases/download/v1.2.5.0/DBVisual-ACUSTICA-1.2.5.0-macOS-arm64.dmg) | 85148201 |

In 1.2.5.0, **Standard** starts on Home with seven examples. **ACUSTICA** opens ten acoustics workbooks, each with its own editable SQLite file. Select a workbook to inspect source cells, recalculate a formula and compare its chart. Use **Home** to return to the catalogue.

Both editions include Python. On Windows 10 or 11 x64, run the installer. On an Apple Silicon Mac, copy the app from the disk image to Applications. Check [file sizes, SHA-256 digests and requirements](https://github.com/stefanofante/visualdb/blob/master/docs/packaging.md).

## Demo catalogue and Excel tools in the 1.2.6.0 source

The installers above are for 1.2.5.0. These steps apply to the
[current source](https://github.com/stefanofante/visualdb/tree/master). See [changes in 1.2.6.0](https://github.com/stefanofante/visualdb/blob/master/CHANGELOG.md).

Choose **Home → Open demo database → ACUSTICA**. The Windows and macOS
builds each include all ten workbooks. Open one and change an input on
**Calculation**. Select a source tab to inspect the original cells and formulas.
Use the **ACUSTICA** link above the calculation to return to the catalogue.

The room and tonal examples keep their existing data in the demo database.
DBVisual creates a separate SQLite file for each of the other eight workbooks
when you first open it. Earlier ACUSTICA installations keep their own profiles.

1. Choose **Import Excel**, check the worksheet and range, and select the key
   fields. For a composite relationship, map every field of the parent key.
   Review the row counts and SQL before loading.
2. Choose **Create application from Excel**. In the worksheet map, follow ← to
   the source and → to a sheet that uses its values. A hidden sheet can supply
   calculations. Macros stay in the original file and cannot run in DBVisual.
   Check unresolved formulas and compare results with a fresh Excel calculation.
3. Save a measure to reuse in a result form. Use **Explain change** to inspect
   contributions. A partial period cannot establish the change in the full total.
4. In **Compare**, the observed value times the factor is expressed in reference
   units. Use 0.001 for grams against kilograms. Check the preview and direction
   before accepting a write. Deletions require separate confirmation.

To distribute an application, export it and bind the package to local connections
at installation. Review the permitted actions in Runtime. Test local rules before
enabling them. For an assistant draft, review the shared fields and each proposed
object before saving.

## Choose a task

| Guide | What to check |
| --- | --- |
| [1. Open an existing database](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) | Open a table and check which database will receive your edits. |
| [2. Import sales from a CSV file](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) | Create a SQLite file and import two sales with a primary key so you can edit the rows. |
| [3. Edit and report on the same sales](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) | Save a quantity in a sheet, edit another in a form and find both changes in a report. |
| [4. Trace revenue to individual sales](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area) | Find the sale behind the North share of January revenue. |
| [5. Calculate the effect of a discount](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook) | Calculate how many more lamps you need to sell at a lower price. |
| [6. Check an optical measurement](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements) | Find the reading excluded from the mean and publish a spectrum from Python. |
| [7. Use the assistant and connect an MCP client](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP) | Review the data in a request and limit what a client can read. |
| [8. Share a record form](https://github.com/stefanofante/visualdb/wiki/Share-a-record-form) | Choose which records a recipient can edit and when access ends. |

## Which database to use

**For your own data**, choose **Open database** on Home for a SQLite or DuckDB file, or **Connect to server** for a server profile. Both desktop editions include Python.

**For the import and editing guides**, [download training-sales.csv](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv) and use a separate file named `training.sqlite`. In the editing exercise, you will change two quantities in that file.

**For sales, notebooks and measurements**, choose **Home → Open demo database** in DBVisual (Standard in 1.2.5.0). DBVisual creates a personal copy the first time and keeps your changes. The guide uses the original values in the 1.2.5.0 sample. If yours differ, check the selected dates, filters and saved edits. Earlier copies can contain fewer sales.

[![Demo index with links to the source rows, analyses and notebooks](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/demo-chooser.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/demo-chooser.png)

## Find a command

Open **Help** in the top bar for the offline manual. In a narrow window, expand **Guide topics**. **Back to app** returns to the editor. **Online user guide** opens this Wiki in a browser.

[Installation instructions](https://github.com/stefanofante/visualdb/blob/master/README.md) · [MCP specification](https://github.com/stefanofante/visualdb/blob/master/docs/spec.md#1176-local-model-context-protocol-server)
