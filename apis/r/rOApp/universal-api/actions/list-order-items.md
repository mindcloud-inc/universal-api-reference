# RO App: List Order Items



```
POST https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-order-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RO App `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-order-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rOApp/actions/list-order-items/run', {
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
| `orderId` | number | yes | Order ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignee_id": 1,
      "comment": "string",
      "cost": 1,
      "discount": {
        "amount": 1,
        "percentage": 1,
        "sponsor": "string",
        "type": "string"
      },
      "entity_id": 1,
      "price": 1,
      "quantity": 1,
      "tax_ids": [
        1
      ],
      "warranty": {
        "period": "string",
        "periodUnits": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignee_id` | number |  |
| `comment` | string |  |
| `cost` | number |  |
| `discount` | object |  |
| `discount.amount` | number |  |
| `discount.percentage` | number |  |
| `discount.sponsor` | string |  |
| `discount.type` | string |  |
| `entity_id` | number |  |
| `price` | number |  |
| `quantity` | number |  |
| `tax_ids` | array<number> |  |
| `warranty` | object |  |
| `warranty.period` | string |  |
| `warranty.periodUnits` | string |  |

## Native endpoint

Through the native RO App API, this operation is `GET /orders/:order_id/items` (base URL `https://api.roapp.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-order-items.md) for the provider-specific parameters and requirements.

