# Datamuse Universal API Examples

These examples use the MindCloud API key and Datamuse connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Find Adjectives For Noun

Finds adjectives that often describe a noun in Datamuse.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-adjectives-for-noun/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "noun": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datamuse/actions/find-adjectives-for-noun/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "noun": "string"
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
      "score": 1,
      "word": "string"
    }
  ],
  "meta": {}
}
```

See the full [Find Adjectives For Noun action reference](actions/find-adjectives-for-noun.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/datamuse/latest/actions/find-adjectives-for-noun).
