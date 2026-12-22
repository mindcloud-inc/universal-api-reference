# MRPeasy: List Manufacturing Orders

Retrieves manufacturing orders from MRPeasy.

```
POST https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/list-manufacturing-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MRPeasy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/list-manufacturing-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mrpeasy/actions/list-manufacturing-orders/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MRPeasy API returns.

## Native endpoint

Through the native MRPeasy API, this operation is `GET /manufacturing-orders` (base URL `https://api.mrpeasy.com/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-manufacturing-orders.md) for the provider-specific parameters and requirements.

