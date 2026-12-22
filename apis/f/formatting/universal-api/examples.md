# Formatting Universal API Examples

These examples use the MindCloud API key and Formatting connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Encode URL

Encodes a URL string in the Formatting app.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/formatting/actions/encode-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/formatting/actions/encode-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input": "string"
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
      "encodedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Encode URL action reference](actions/encode-url.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/formatting/latest/actions/encode-url).
