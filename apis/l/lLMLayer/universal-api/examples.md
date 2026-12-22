# LLMLayer Universal API Examples

These examples use the MindCloud API key and LLMLayer connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Web

Searches the web in LLMLayer for raw results.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Search query"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Search query"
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
      "cost": 1,
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Search Web action reference](actions/search-web.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/lLMLayer/latest/actions/search-web).
