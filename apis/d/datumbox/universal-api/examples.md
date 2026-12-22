# Datumbox Universal API Examples

These examples use the MindCloud API key and Datumbox connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Language Detection

Detects a document's language in Datumbox.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/language-detection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "Enter the text to analyze for language detection."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datumbox/actions/language-detection/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "Enter the text to analyze for language detection."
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
      "result": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Language Detection action reference](actions/language-detection.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/datumbox/latest/actions/language-detection).
