# Ordoro: List Manufacturing Orders

Retrieves manufacturing orders from Ordoro.

```
POST https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/list-manufacturing-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ordoro `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/list-manufacturing-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ordoro/actions/list-manufacturing-orders/run', {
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

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "limit": 1,
      "manufacturingOrder": [
        {}
      ],
      "offset": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `limit` | number |  |
| `manufacturingOrder` | array<object> |  |
| `offset` | number |  |

## Native endpoint

Through the native Ordoro API, this operation is `GET /v3/manufacturing_order` (base URL `https://api.ordoro.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-manufacturing-orders.md) for the provider-specific parameters and requirements.

