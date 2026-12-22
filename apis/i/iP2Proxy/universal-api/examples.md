# IP2Proxy Universal API Examples

These examples use the MindCloud API key and IP2Proxy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Proxy Lookup

Retrieves proxy details for an IP address from IP2Proxy.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iP2Proxy/actions/get-proxy-lookup/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iP2Proxy/actions/get-proxy-lookup/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Proxy Lookup action reference](actions/get-proxy-lookup.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/iP2Proxy/latest/actions/get-proxy-lookup).
