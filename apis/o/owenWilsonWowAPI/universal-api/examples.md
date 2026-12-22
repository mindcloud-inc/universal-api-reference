# Owen Wilson Wow API Universal API Examples

These examples use the MindCloud API key and Owen Wilson Wow API connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Ordered Wow



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-ordered-wow/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "index": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/owenWilsonWowAPI/actions/get-ordered-wow/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "index": 1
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
      "audio": "https://example.com",
      "character": "string",
      "current_wow_in_movie": 1,
      "director": "string",
      "full_line": "string",
      "movie": "string",
      "movie_duration": "string",
      "poster": "https://example.com",
      "release_date": "string",
      "timestamp": "string",
      "total_wows_in_movie": 1,
      "video": {},
      "year": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Ordered Wow action reference](actions/get-ordered-wow.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/owenWilsonWowAPI/latest/actions/get-ordered-wow).
