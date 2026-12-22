# Understory: List Order Transactions

Retrieves order transactions from Understory.

```
POST https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-order-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Understory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-order-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/understory/actions/list-order-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The unique identifier of the order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "items": [
        {
          "amount": {
            "currency": "string",
            "exponent": 1,
            "value": 1
          },
          "created_at": "2026-05-07T12:00:00.000Z",
          "details": {
            "gift_card_id": "string",
            "type": "string"
          },
          "id": "string",
          "provider": "string",
          "status": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `items[].amount.currency` | string |  |
| `items[].amount.exponent` | number |  |
| `items[].amount.value` | number |  |
| `items[].created_at` | date |  |
| `items[].details.gift_card_id` | string |  |
| `items[].details.type` | string |  |
| `items[].id` | string |  |
| `items[].provider` | string |  |
| `items[].status` | string |  |

## Native endpoint

Through the native Understory API, this operation is `GET /v1/orders/{{orderId}}/transactions` (base URL `https://api.understory.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-order-transactions.md) for the provider-specific parameters and requirements.

