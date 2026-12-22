# <img src="https://images.mindcloud.co/apps/icons/coda_1773239429810.png" alt="Coda logo" width="28" height="28"> Coda: Universal API

Coda: Manage docs, tables, rows, pages, and buttons

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/coda/latest
- **Category:** Productivity / Knowledge Management
- **Actions:** 24
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://coda.io
- **Vendor API docs:** https://coda.io/developers/apis/v1

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Docs](actions/list-docs.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coda/actions/list-docs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

## Actions (24)

### Button

| Action | Operation | Description |
| --- | --- | --- |
| [Push Button](actions/push-button.md) | update | Pushes a button in a Coda table row. |

### Column

| Action | Operation | Description |
| --- | --- | --- |
| [Get Column](actions/get-column.md) | read | Retrieves column details from a Coda table. |
| [List Columns](actions/list-columns.md) | read | Retrieves columns from a Coda table. |

### Control

| Action | Operation | Description |
| --- | --- | --- |
| [Get Control](actions/get-control.md) | read | Retrieves control details from a Coda doc. |
| [List Controls](actions/list-controls.md) | read | Retrieves controls from a Coda doc. |

### Doc

| Action | Operation | Description |
| --- | --- | --- |
| [Create Doc](actions/create-doc.md) | create | Creates a new doc in Coda. |
| [Delete Doc](actions/delete-doc.md) | delete | Deletes a doc from a Coda workspace. |
| [Get Doc](actions/get-doc.md) | read | Retrieves details for a Coda doc. |
| [List Docs](actions/list-docs.md) | read | Retrieves accessible docs from Coda workspaces. |
| [Update Doc](actions/update-doc.md) | update | Updates metadata for a Coda doc. |

### Formula

| Action | Operation | Description |
| --- | --- | --- |
| [Get Formula](actions/get-formula.md) | read | Retrieves formula details from a Coda doc. |
| [List Formulas](actions/list-formulas.md) | read | Retrieves formulas from a Coda doc. |

### Page

| Action | Operation | Description |
| --- | --- | --- |
| [Create Page](actions/create-page.md) | create | Creates a new page in a Coda doc. |
| [Delete Page](actions/delete-page.md) | delete | Deletes a page from a Coda doc. |
| [Get Page](actions/get-page.md) | read | Retrieves page details from a Coda doc. |
| [List Pages](actions/list-pages.md) | read | Retrieves pages from a Coda doc. |
| [Update Page](actions/update-page.md) | update | Updates a page in a Coda doc. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Delete Row](actions/delete-row.md) | delete | Deletes a row from a Coda table. |
| [Get Row](actions/get-row.md) | read | Retrieves row details from a Coda table. |
| [List Rows](actions/list-rows.md) | read | Retrieves rows from a Coda table. |
| [Update Row](actions/update-row.md) | update | Updates a row in a Coda table. |
| [Upsert Rows](actions/upsert-rows.md) | create | Inserts or updates rows in a Coda table. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [Get Table](actions/get-table.md) | read | Retrieves table details from a Coda doc. |
| [List Tables](actions/list-tables.md) | read | Retrieves tables from a Coda doc. |

