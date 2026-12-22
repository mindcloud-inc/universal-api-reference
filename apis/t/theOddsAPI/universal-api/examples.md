# The Odds Universal API Examples

These examples use the MindCloud API key and The Odds connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Sports

Retrieves supported sports from The Odds API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/theOddsAPI/actions/list-sports/run', {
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
      "active": true,
      "description": "string",
      "group": "string",
      "has_outrights": true,
      "key": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Sports action reference](actions/list-sports.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/theOddsAPI/latest/actions/list-sports).
