# Pexels Universal API Examples

These examples use the MindCloud API key and Pexels connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Photos

Finds photos in Pexels by search query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/search-photos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pexels/actions/search-photos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
      "next_page": "string",
      "page": 1,
      "per_page": 1,
      "photos": [
        {}
      ],
      "prev_page": "string",
      "total_results": 1
    }
  ],
  "meta": {}
}
```

See the full [Search Photos action reference](actions/search-photos.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pexels/latest/actions/search-photos).
