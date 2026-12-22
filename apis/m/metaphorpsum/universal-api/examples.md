# Metaphorpsum Universal API Examples

These examples use the MindCloud API key and Metaphorpsum connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Metaphor Paragraphs



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paragraphCount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metaphorpsum/actions/get-metaphor-paragraphs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paragraphCount": 1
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
      "text": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Metaphor Paragraphs action reference](actions/get-metaphor-paragraphs.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/metaphorpsum/latest/actions/get-metaphor-paragraphs).
