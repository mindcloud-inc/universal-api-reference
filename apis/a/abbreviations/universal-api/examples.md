# Abbreviations Universal API Examples

These examples use the MindCloud API key and Abbreviations connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Lookup Abbreviation



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/abbreviations/actions/lookup-abbreviation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "term": "asap"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/abbreviations/actions/lookup-abbreviation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "term": "asap"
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
      "category": "string",
      "categoryname": "Ava Chen",
      "definition": "string",
      "id": "string",
      "score": "string",
      "term": "string"
    }
  ],
  "meta": {}
}
```

See the full [Lookup Abbreviation action reference](actions/lookup-abbreviation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/abbreviations/latest/actions/lookup-abbreviation).
