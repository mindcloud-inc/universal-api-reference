# Snowflake Universal API Examples

These examples use the MindCloud API key and Snowflake connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Execute SQL Statement

Submit an SQL statement for execution.

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/snowflakeSQL/latest/actions/execute-sql-statement?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/snowflakeSQL/latest/actions/execute-sql-statement?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Execute SQL Statement action reference](actions/execute-sql-statement.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/snowflakeSQL/latest/actions/execute-sql-statement).
