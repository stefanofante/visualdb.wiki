# 8. Share a record form

[Italiano](https://github.com/stefanofante/visualdb/wiki/Condividere-una-maschera)

Give a recipient access to the North sale in the [Training sales form](https://github.com/stefanofante/visualdb/wiki/Create-a-sheet-form-and-report). Start with **Read only** so you can check what the recipient sees before allowing any edits.

## Start the HTTPS service

1. Open **Settings → Shared forms**. For a test on this computer, leave **IPv4** at `127.0.0.1` and choose a free HTTPS port, such as `8443`. For a recipient on your private network, choose an address they can reach.
2. Enter absolute paths to a matching certificate and private key, both in PEM format. The recipient’s browser must trust the certificate for the chosen address.
3. Choose **Enable** and check the HTTPS address. Shared forms run on a separate service. The desktop interface and local REST API stay on loopback.

[![Shared forms with the local HTTPS address, certificate fields and Publish revision](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sharing-settings.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/sharing-settings.png)

## Limit access to one sale

Choose **Publish revision**. Use a saved **Record editor** form based on a single SQLite table with a primary key. Use direct fields. Joins, query filters, parameters and form rules prevent publication. Attachment and lookup fields are unavailable.

| Setting | Value for this exercise |
| --- | --- |
| **Workspace** | `Training` |
| **Recipient** | A name you can identify later in the log |
| **Role** | **Read only** |
| **Form revision** | `Training sales form` |
| **Visible fields** | `sale_id`, `sales_area`, `product` and `quantity` |
| **Row condition** | Choose `sale_id` and enter `1` in the **=** field |
| **Valid for (hours)** | `1` |
| **Allow CSV export** | Leave unchecked |

Choose **Preview**. Check the recipient, revision, row condition, fields, expiry and CSV permission. If they match, choose **Publish revision** and copy the access token. Keep it private. The recipient needs the HTTPS address and token. Keep the private key on the computer running the service.

## Check the recipient’s view

Open the HTTPS address and use the token to open the form. After the editing exercise, the recipient should see sale **1**, **North**, **Desk lamp**, quantity **8**. Sale 2, production cost and CSV export should all be unavailable.

To allow an update, choose **Editor** for a new grant and select only `quantity` under **Editable fields**. A field used in **Row condition** cannot be edited. A **Label designer** can change labels. CSV export always needs its own permission.

If a record changes while the form is open, reopen it to check the current values before submitting another update. After changing a form definition, review the new revision before sharing it.

## End access

In **Settings → Shared forms**, check **Operation log**. Choose **Revoke** beside a grant to block that recipient’s next request. Choose **Stop** to disconnect everyone. Revoking access cannot withdraw files a recipient has already downloaded.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Use the assistant and connect an MCP client](https://github.com/stefanofante/visualdb/wiki/Use-the-assistant-and-MCP)
