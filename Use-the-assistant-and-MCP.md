# 7. Use the assistant and MCP

[Home](https://github.com/stefanofante/visualdb/wiki) · [8. Share a record form](https://github.com/stefanofante/visualdb/wiki/Share-a-record-form)

## From a question to a saved report

Choose **AI assistant** beside Help, or **Describe a report** in New report. Draft your question. Select the database by its full context, then select only the tables and fields needed for this question.

For a fresh demo, choose **sale**, **sales_area**, **quantity** and **unit_price_eur**. Ask for the sum of quantity times unit price by sales area. Ask for a pie chart in the next message. Check the period before comparing the result with the [January example](https://github.com/stefanofante/visualdb/wiki/Understand-revenue-by-area).

## Configure a provider

- For an API provider, enter the model and key in the panel. Local Ollama can use an installed model. With a compatible endpoint, check the exact destination.
- For an eligible ChatGPT account, install a compatible native Codex runtime. Select the account mode and use **Sign in with ChatGPT**. Finish the official login. Check the available models and usage. DBVisual cannot read existing ChatGPT conversations.
- Test the connection and save to return to the unsent draft. Provider tests and requests can incur charges.

Review the outgoing request and history each time. Rows are excluded by default. Sending selected saved values requires separate consent for that request. Check the proposal, review SQL or formulas and save in the intended application. A notebook cell requires a separate decision to run. Confirm each table creation only after reviewing its SQL.

## Connect an external client

**Settings → AI & MCP** works independently of the panel. Start with **stdio** for a local client or choose Streamable HTTP on loopback. Authorize one client, choose the database and fields, select any shared objects, and limit permissions, row count and lifetime. Allow transmission only when you trust the destination. Copy the configuration and protect the token.

Use the connection test, check the operation log and review proposals locally. Revoke a grant to block future requests. The [MCP guide](https://github.com/stefanofante/visualdb/blob/master/docs/mcp.md) lists the tools, restrictions and setup for compatible clients. A cloud service cannot reach loopback directly. DBVisual starts no tunnel.
