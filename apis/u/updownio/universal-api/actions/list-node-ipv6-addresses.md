# updown.io: List Node IPv6 Addresses

Retrieves node IPv6 addresses from updown.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-node-ipv6-addresses/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a updown.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-node-ipv6-addresses/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/updownio/actions/list-node-ipv6-addresses/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native updown.io API returns.

## Native endpoint

Through the native updown.io API, this operation is `GET /nodes/ipv6` (base URL `https://updown.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-node-ipv6-addresses.md) for the provider-specific parameters and requirements.

