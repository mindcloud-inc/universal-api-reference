# api4ai Universal API Examples

These examples use the MindCloud API key and api4ai connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get OCR API Version

Retrieves the OCR API version from api4ai.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-ocrapi-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/api4ai/actions/get-ocrapi-version/run', {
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
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get OCR API Version action reference](actions/get-ocrapi-version.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/api4ai/latest/actions/get-ocrapi-version).
