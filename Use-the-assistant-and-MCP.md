# 7. Use the assistant and connect an MCP client

[Italiano](https://github.com/stefanofante/visualdb/wiki/Assistente-e-MCP)

Use **AI assistant** in DBVisual to draft a report. Use **Settings → AI & MCP** to give a separate client access to selected data or saved objects. The two features work independently and start disabled.

## Draft a January sales report

1. Open **DBVisual Demo**. Choose **AI assistant** beside Help, or choose **Describe a report** in **New report**.
2. Select the demo database. Under **Tables and columns to send**, select `sale`. Include `sale_date`, `sales_area`, `quantity` and `unit_price_eur`. The date field lets the report separate January from the other months.
3. Enter this request.

> Create a read-only report for sales from January 1 through January 31, 2026. Group by sales area. For each area, sum quantity multiplied by unit price in euros. Sort by revenue, highest first.

If the assistant is off, choose **Enable and configure**. Select the provider and model. For an API provider, enter the key in the provider settings. For local Ollama, select an installed model. With a compatible endpoint, check its address. **Test connection** can incur a charge. Save to return to the unsent draft.

**Sign in with ChatGPT** requires an eligible account and a supported Codex runtime. Finish sign-in through the account window. DBVisual cannot read your existing ChatGPT conversations.

## Check what leaves the computer

Before choosing **Send once**, read the destination, question, selected fields, history and any code or formula included in the request. The column names are enough to draft this report. Leave **Include selected rows once** off.

Sending saved values requires separate approval for each request. The limit is 20 rows and 8 KiB per request. **Cancel request** stops the response. The provider may already have received the data. Use **New conversation** to start a different topic.

## Verify the proposed report

Check that the query includes January 31 and excludes February 1. It should multiply price by quantity on each sale before summing by area. Check the destination application and connection, then save and open the report. Compare the result with the [January revenue chart](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area).

| Area | Expected revenue |
| --- | ---: |
| North | €300 |
| South | €200 |

To add a chart, ask for a pie chart in the same conversation and review the proposed fields. For schema changes, review and confirm each statement separately. If a proposal contains Python, inserting a cell or saving a notebook leaves the code idle.

## Authorize an external MCP client

[![MCP transports, connection test and Authorize client in Settings](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/mcp-settings.png)](https://raw.githubusercontent.com/wiki/stefanofante/visualdb/images/mcp-settings.png)

1. In **Settings → AI & MCP**, choose **stdio** if the client starts its own process. Choose **Streamable HTTP** for a client connecting to DBVisual at `127.0.0.1` on this computer.
2. Choose **Enable**, then **Test connection**. The test checks the protocol without granting access to a database.
3. Choose **Authorize client**. Name the client and select one database. Pick the tables, columns and any saved objects it needs. For a first check, grant **Schema** access to the four sales fields above. Leave **Send values to client** off.
4. Set a row limit and **Valid for (hours)**. Copy the token into the client’s private configuration. Use a separate grant for each client.
5. Ask the client to list the columns of `sale`. Check **Operation log** in DBVisual. To allow previews, aggregates or results, grant the corresponding permission and enable **Send values to client**. A client can forward responses to another service.

## Read a saved notebook result

Save the [discount calculation](https://github.com/stefanofante/visualdb/wiki/Use-the-discount-notebook) after it finishes. Share both the notebook and its SQLite source, including the input report. Review every published column before granting **Saved results** and allowing values to be sent. A result can contain calculated values beyond the selected source columns.

Reading a saved result leaves Python idle. If MCP rejects an outdated or failed result, correct the source or code, rerun the publishing cell and save again. Compare the total row count with the returned rows and check whether the response is partial.

Review incoming proposals locally under **Proposals to review**. Choose **Revoke** to block further requests. The [MCP specification](https://github.com/stefanofante/visualdb/blob/master/docs/spec.md#1176-local-model-context-protocol-server) describes supported data sources, transports and access limits.

---

[Home](https://github.com/stefanofante/visualdb/wiki) | [Previous · Check an optical measurement](https://github.com/stefanofante/visualdb/wiki/Work-with-measurements) | [Next · Share a record form](https://github.com/stefanofante/visualdb/wiki/Share-a-record-form)
