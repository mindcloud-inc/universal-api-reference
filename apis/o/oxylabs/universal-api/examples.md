# Oxylabs Universal API Examples

These examples use the MindCloud API key and Oxylabs connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Google Web

Searches Google web results with Oxylabs.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oxylabs/actions/search-google-web/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oxylabs/actions/search-google-web/run', {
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
      "job": {},
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Search Google Web action reference](actions/search-google-web.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/oxylabs/latest/actions/search-google-web).
