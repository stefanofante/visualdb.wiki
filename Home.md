# DBVisual user guide

Learn DBVisual by following five short workflows with editable demonstration data.

> **Release in preparation: DBVisual 1.2.2.0.** The five workflows were personally run on 1 December 2026 against [source commit 0eacc1f58ea0ce18e19059ee95fbab1bdad4b434](https://github.com/stefanofante/visualdb/commit/0eacc1f58ea0ce18e19059ee95fbab1bdad4b434). The README/Help access link is delivered by [6544147](https://github.com/stefanofante/visualdb/commit/6544147006879e5df02f299ea786b05fa61291a5) and was checked with the bundled offline manual still open. Screenshots are actual PNG captures of the application in Windows web mode, Chromium 159, 100% zoom, Compact density and Light appearance, using an initially empty profile and a fresh sample database. They are not mockups.

The current latest published installer may precede this work. Use a build of the identified revision when following the release-specific controls. See the [README installation instructions](https://github.com/stefanofante/visualdb#readme); from a configured source checkout, `python main.py --mode web` opens the local application. This guide verifies web-mode workflows, not native file dialogs or installed macOS packages.

## Choose a path

| Path | You will finish with |
| --- | --- |
| [1. Open an existing database](https://github.com/stefanofante/visualdb/wiki/Open-an-existing-database) | The rows of an existing table, without saving a sheet. |
| [2. Create SQLite and import CSV](https://github.com/stefanofante/visualdb/wiki/Create-SQLite-and-import-CSV) | A SQLite database containing two imported sales. |
| [3. Create a sheet, form and report](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report) | Three saved views of the same data and verified edits. |
| [4. Understand revenue by sales area](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area) | A 500 EUR pie with 60%/40% shares and traceable source rows. |
| [5. Use the discount notebook](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook) | A result table and a bar changing from +4 to +10 units. |

## Before you start

1. Open DBVisual. If the side menu is hidden, click **Menu**.
2. Choose **Sample database**. On first use, DBVisual creates a writable personal copy and registers **DBVisual Demo**. Later uses preserve your edits.
3. For the figures in paths 4 and 5, use the unmodified January 2026 demo sales: 6 North and 4 South units of Desk lamp, each at 50 EUR, with production unit cost 30 EUR. If you have already changed your demo, use a separate clean installation/profile rather than deleting personal data.
4. Paths 2 and 3 use a separate `training` database, so their edits leave the original demo totals intact. On Windows the examples use the non-personal folder `C:\DBVisualGuide`; create it before path 2, or substitute another writable folder. Folder creation and CSV download use your operating system/browser; the remaining steps happen in DBVisual.

No production data, credentials or personal paths appear in the screenshots. Every illustrated application procedure was executed; **none of the five paths remains pending verification**. Click a screenshot to open its full-resolution PNG. Wide tables can be scrolled horizontally.

The in-app **Help** remains available offline. **Help → Online user guide** opens this Wiki in another tab. The Wiki needs internet access.

[Download the training sales CSV](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/downloads/training-sales.csv) · [Project README](https://github.com/stefanofante/visualdb#readme) · [Changelog](https://github.com/stefanofante/visualdb/blob/master/CHANGELOG.md)

[![Help preserves the offline manual and links to the Online user guide](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/00-help-online-and-offline.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/00-help-online-and-offline.png)
