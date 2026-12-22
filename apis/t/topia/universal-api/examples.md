# Topia Universal API Examples

These examples use the MindCloud API key and Topia connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Worlds

Retrieves worlds available to your Topia account.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-worlds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/topia/actions/list-worlds/run', {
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
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "name": "Ava Chen",
      "urlSlug": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Worlds action reference](actions/list-worlds.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/topia/latest/actions/list-worlds).
