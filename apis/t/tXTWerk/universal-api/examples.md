# TXT Werk Universal API Examples

These examples use the MindCloud API key and TXT Werk connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Analyze Text

Analyzes text content in TXT Werk.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "services": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tXTWerk/actions/analyze-text/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "services": "string"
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
      "categories": [
        {
          "confidence": 1,
          "label": "string"
        }
      ],
      "language": "string",
      "tags": [
        {
          "confidence": 1,
          "term": "string"
        }
      ],
      "text": "string",
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

See the full [Analyze Text action reference](actions/analyze-text.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tXTWerk/latest/actions/analyze-text).
