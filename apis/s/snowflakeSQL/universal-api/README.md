# <img src="https://images.mindcloud.co/apps/icons/6453780_1760383156801.png" alt="Snowflake logo" width="28" height="28"> Snowflake: Universal API

Snowflake through the MindCloud Universal API.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/snowflakeSQL/latest
- **Category:** Business Intelligence / Data Warehouse
- **Actions:** 2
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://www.snowflake.com/en/
- **Vendor API docs:** https://docs.snowflake.com/en/developer-guide/snowflake-rest-api/reference

## Quickstart

Every action below is called through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Execute SQL Statement](actions/execute-sql-statement.md):

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/snowflakeSQL/latest/actions/execute-sql-statement?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

## Actions (2)

### Query

| Action | Method | Description |
| --- | --- | --- |
| [Execute SQL Statement](actions/execute-sql-statement.md) | GET | Submit an SQL statement for execution. |
| [Execute SQL Statement With Pagination](actions/execute-sql-statement-with-pagination.md) | GET | Submit an SQL statement for execution. |

