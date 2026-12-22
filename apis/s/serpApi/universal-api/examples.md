# SerpApi Universal API Examples

These examples use the MindCloud API key and SerpApi connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Google

Retrieves Google search results from SerpApi.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serpApi/actions/search-google/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "string"
    },
    limit: 25,
    offset: 0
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
      "displayed_link": "https://example.com",
      "link": "https://example.com",
      "snippet": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

See the full [Search Google action reference](actions/search-google.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/serpApi/latest/actions/search-google).
