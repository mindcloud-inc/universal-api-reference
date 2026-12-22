# Snowflake Universal API Examples

These examples use the MindCloud API key and Snowflake connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Execute SQL Statement

Submit an SQL statement for execution.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snowflakeSQL/actions/execute-sql-statement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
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
