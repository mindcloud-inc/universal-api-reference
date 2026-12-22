# You.com Universal API Examples

These examples use the MindCloud API key and You.com connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search

Retrieves search results from You.com.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/youcom/actions/search/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
      "metadata": {
        "latency": 1,
        "query": "string",
        "searchUuid": "string"
      },
      "results": {
        "web": [
          [
            {}
          ]
        ]
      }
    }
  ],
  "meta": {}
}
```

See the full [Search action reference](actions/search.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/youcom/latest/actions/search).
