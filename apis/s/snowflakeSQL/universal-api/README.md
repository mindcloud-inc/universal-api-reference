# <img src="https://images.mindcloud.co/apps/icons/6453780_1760383156801.png" alt="Snowflake logo" width="28" height="28"> Snowflake: Universal API

Snowflake through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snowflakeSQL/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.snowflake.com/en/
- **Vendor API docs:** https://docs.snowflake.com/en/developer-guide/snowflake-rest-api/reference

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Execute SQL Statement](actions/execute-sql-statement.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (2)

### Query

| Action | Operation | Description |
| --- | --- | --- |
| [Execute SQL Statement](actions/execute-sql-statement.md) | read | Submit an SQL statement for execution. |
| [Execute SQL Statement With Pagination](actions/execute-sql-statement-with-pagination.md) | read | Submit an SQL statement for execution. |

