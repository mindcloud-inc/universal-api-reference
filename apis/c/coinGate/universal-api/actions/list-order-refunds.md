# CoinGate: List Order Refunds

Retrieves refunds for a specific CoinGate order.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-order-refunds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-order-refunds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-order-refunds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | CoinGate order ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currentPage": 1,
      "perPage": 1,
      "refunds": [
        {
          "id": 1
        }
      ],
      "totalPages": 1,
      "totalRefunds": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currentPage` | number |  |
| `perPage` | number |  |
| `refunds[].id` | number |  |
| `totalPages` | number |  |
| `totalRefunds` | number |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /orders/:order_id/refunds` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-order-refunds.md) for the provider-specific parameters and requirements.

