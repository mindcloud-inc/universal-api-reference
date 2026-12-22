# ClickHouse Universal API Examples

These examples use the MindCloud API key and ClickHouse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Organizations



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clickHouse/actions/get-organizations/run', {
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
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "enableCoreDumps": true,
      "id": "string",
      "name": "Ava Chen",
      "privateEndpoints": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Organizations action reference](actions/get-organizations.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/clickHouse/latest/actions/get-organizations).
