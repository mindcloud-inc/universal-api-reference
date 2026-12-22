# Biyo POS Universal API Examples

These examples use the MindCloud API key and Biyo POS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Categories

Retrieves category records from Biyo POS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/biyoPOS/actions/list-categories/run', {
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
      "archived": true,
      "color": 1,
      "description": "string",
      "id": 1,
      "image": "string",
      "name": "Ava Chen",
      "parent": {},
      "sorting": 1
    }
  ],
  "meta": {}
}
```

See the full [List Categories action reference](actions/list-categories.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/biyoPOS/latest/actions/list-categories).
