# Wikipedia Universal API Examples

These examples use the MindCloud API key and Wikipedia connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Pages

Finds pages in Wikipedia by search query.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/search-pages/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wikipedia/actions/search-pages/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "batchcomplete": true,
      "continue": {},
      "query": {}
    }
  ],
  "meta": {}
}
```

See the full [Search Pages action reference](actions/search-pages.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wikipedia/latest/actions/search-pages).
