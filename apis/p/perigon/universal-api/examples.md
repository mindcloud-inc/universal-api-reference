# Perigon Universal API Examples

These examples use the MindCloud API key and Perigon connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Articles

Finds news articles in Perigon by keywords and filters.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-articles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/perigon/actions/search-articles/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
      "articles": [
        {}
      ],
      "numResults": 1,
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Search Articles action reference](actions/search-articles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/perigon/latest/actions/search-articles).
