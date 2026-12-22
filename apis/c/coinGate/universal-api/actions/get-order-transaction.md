# CoinGate: Get Order Transaction

Retrieves a blockchain transaction for a CoinGate order.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-order-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-order-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/get-order-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "id": "string"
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
| `id` | string | yes | CoinGate blockchain transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": "string",
      "id": 1,
      "networkConfirmations": 1,
      "status": "string",
      "txid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `id` | number |  |
| `networkConfirmations` | number |  |
| `status` | string |  |
| `txid` | string |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /orders/:order_id/blockchain_transactions/:id` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-transaction.md) for the provider-specific parameters and requirements.

