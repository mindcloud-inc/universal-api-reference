# Waze Deep Links Universal API Examples

These examples use the MindCloud API key and Waze Deep Links connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Search Address

Generates a Waze deep link URL to search an address.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "q": "66 Acacia Avenue"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wazeDeepLinks/actions/search-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "q": "66 Acacia Avenue"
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
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Search Address action reference](actions/search-address.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wazeDeepLinks/latest/actions/search-address).
