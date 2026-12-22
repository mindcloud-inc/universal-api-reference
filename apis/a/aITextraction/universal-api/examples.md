# AI Textraction Universal API Examples

These examples use the MindCloud API key and AI Textraction connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Extract Data

Extracts user-defined entities from unstructured text with AI Textraction.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aITextraction/actions/extract-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "text": "string",
    "entities": {}
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aITextraction/actions/extract-data/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "text": "string",
      "entities": {}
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

See the full [Extract Data action reference](actions/extract-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aITextraction/latest/actions/extract-data).
