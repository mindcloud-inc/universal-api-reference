# HTTP Universal API Examples

These examples use the MindCloud API key and HTTP connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Send HTTP Request

Sends an HTTP request to any URL.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/httpRequest/actions/send-http-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com/path?query=value",
    "method": "DELETE"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/httpRequest/actions/send-http-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com/path?query=value",
      "method": "DELETE"
    }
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

See the full [Send HTTP Request action reference](actions/send-http-request.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/httpRequest/latest/actions/send-http-request).
