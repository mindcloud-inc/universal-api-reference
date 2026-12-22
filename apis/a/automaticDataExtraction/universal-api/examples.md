# Automatic Data Extraction Universal API Examples

These examples use the MindCloud API key and Automatic Data Extraction connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract Browser HTML

Extracts browser HTML in Automatic Data Extraction.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-browser-html/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/automaticDataExtraction/actions/extract-browser-html/run', {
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
      "browserHtml": "string",
      "statusCode": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Extract Browser HTML action reference](actions/extract-browser-html.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/automaticDataExtraction/latest/actions/extract-browser-html).
