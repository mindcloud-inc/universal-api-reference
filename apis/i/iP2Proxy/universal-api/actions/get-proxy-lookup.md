# IP2Proxy: Get Proxy Lookup

Retrieves proxy details for an IP address from IP2Proxy.

```
POST https://connect.mindcloud.co/v2/universal/apps/iP2Proxy/actions/get-proxy-lookup/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IP2Proxy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ip` | string | no | Public IPv4 or IPv6 address to look up. Default: `201.42.237.89`. |
| `package` | string | no | IP2Proxy package tier to query. Default: `PX11`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native IP2Proxy API returns.

## Native endpoint

Through the native IP2Proxy API, this operation is `GET /` (base URL `https://api.ip2proxy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-proxy-lookup.md) for the provider-specific parameters and requirements.

