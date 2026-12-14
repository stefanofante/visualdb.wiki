# 8. Share a record form

[Home](https://github.com/stefanofante/visualdb/wiki) · [6. Trace an optical measurement](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements)

Open **Settings → Shared forms**. Sharing is disabled initially. To try it locally, use a certificate trusted for the chosen address and a private key. Start the separate HTTPS service on loopback. Keep the desktop and REST endpoints private.

1. Choose a saved SQLite record form based on a single table with a primary key. Use direct fields. Joins, attachments and existing query filters are unavailable.
2. Enter the workspace and recipient. Select the fields, permitted rows and expiry. Choose a viewer for reading, an editor for permitted updates or a designer for label changes. Allow CSV export separately.
3. Review the preview before publishing. Keep the issued access token private. Open the recipient view over HTTPS and check the visible rows and actions.
4. If the record has changed elsewhere, reopen it to review the current values before submitting another update. Check the activity log. Revoke access to block the next request, or stop the service to close all access.

A new definition revision requires a new review. Revoking a grant cannot withdraw data already downloaded.
