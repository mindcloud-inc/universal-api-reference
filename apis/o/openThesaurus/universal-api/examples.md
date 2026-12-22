# OpenThesaurus Universal API Examples

These examples use the MindCloud API key and OpenThesaurus connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Synonyms



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/openThesaurus/actions/search-synonyms/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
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
      "id": 1,
      "terms": [
        {
          "level": "string",
          "term": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

See the full [Search Synonyms action reference](actions/search-synonyms.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/openThesaurus/latest/actions/search-synonyms).
