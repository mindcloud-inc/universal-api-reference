# Stockpilot: Get Single Order

Retrieves an order from Stockpilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-single-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-single-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-single-order/run', {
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
| `orderPk` | number | no |  |
| `orderNumber` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_at": "2026-05-07T12:00:00.000Z",
      "customer_name": "Ava Chen",
      "id": 1,
      "order_details": {
        "customer_email": "ava@example.com",
        "line_items": [
          [
            {}
          ]
        ],
        "shipping_total": "string",
        "total": "string"
      },
      "order_number": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_at` | date |  |
| `customer_name` | string |  |
| `id` | number |  |
| `order_details.customer_email` | string |  |
| `order_details.line_items[]` | array<object> |  |
| `order_details.line_items[].id` | number |  |
| `order_details.line_items[].quantity` | number |  |
| `order_details.line_items[].retail_price` | string |  |
| `order_details.shipping_total` | string |  |
| `order_details.total` | string |  |
| `order_number` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Stockpilot API, this operation is `GET /orders/get-single` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-single-order.md) for the provider-specific parameters and requirements.

