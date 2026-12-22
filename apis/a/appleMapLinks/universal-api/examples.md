# Apple Map Links Universal API Examples

These examples use the MindCloud API key and Apple Map Links connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Frame Map

Frames a map view in Apple Maps.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/frame-map/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "center": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appleMapLinks/actions/frame-map/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "center": "string"
    }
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
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Frame Map action reference](actions/frame-map.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appleMapLinks/latest/actions/frame-map).
