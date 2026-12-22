# URL to Text Universal API Examples

These examples use the MindCloud API key and URL to Text connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Convert URL to Text

Retrieves extracted webpage or YouTube content from URL to Text.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uRLToText/actions/convert-url-to-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uRLToText/actions/convert-url-to-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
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
      "content": "string",
      "creditsUsed": 1,
      "ogDescription": "string",
      "ogImageUrl": "https://example.com",
      "outputFormat": "string",
      "pageTitle": "string",
      "publishedDate": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com",
      "warning": "string"
    }
  ],
  "meta": {}
}
```

See the full [Convert URL to Text action reference](actions/convert-url-to-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uRLToText/latest/actions/convert-url-to-text).
