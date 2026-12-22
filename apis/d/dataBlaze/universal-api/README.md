# <img src="https://images.mindcloud.co/apps/icons/data-blaze-icon-filled-256_1774544959674.png" alt="Data Blaze logo" width="28" height="28"> Data Blaze: Universal API

Connect to Data Blaze and work with rows in the Mindcloud table. Stage 1 is scaffolded against the official REST API and a fixed safe read action for the Mindcloud table.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/dataBlaze/latest
- **Category:** IT Operations / Database
- **Actions:** 9
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://blaze.today/datablaze/
- **Vendor API docs:** https://blaze.today/datablaze/docs/apis/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [List Table Rows](actions/list-table-rows.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dataBlaze/actions/list-table-rows/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (9)

### Field

| Action | Operation | Description |
| --- | --- | --- |
| [List Table Fields](actions/list-table-fields.md) | read | Retrieves table fields from Data Blaze. |

### Query Result

| Action | Operation | Description |
| --- | --- | --- |
| [Run SQL Query](actions/run-sql-query.md) | read | Runs a SQL query in Data Blaze. |

### Row

| Action | Operation | Description |
| --- | --- | --- |
| [Create Table Row](actions/create-table-row.md) | create | Creates a new table row in Data Blaze. |
| [Delete Table Row](actions/delete-table-row.md) | delete | Deletes an existing table row from Data Blaze. |
| [Get Table Row](actions/get-table-row.md) | read | Retrieves a table row from Data Blaze. |
| [List Table Rows](actions/list-table-rows.md) | read | Retrieves table rows from Data Blaze. |
| [Move Table Row](actions/move-table-row.md) | update | Moves a table row in Data Blaze. |
| [Update Table Row](actions/update-table-row.md) | update | Updates an existing table row in Data Blaze. |

### Table

| Action | Operation | Description |
| --- | --- | --- |
| [List Accessible Tables](actions/list-accessible-tables.md) | read | Retrieves accessible tables from Data Blaze. |

