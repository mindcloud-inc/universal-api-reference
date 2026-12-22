# Order Desk: Get Order Item

Retrieves an order item from Order Desk.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-order-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Order Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-order-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string",
    "orderItemId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-order-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string",
      "orderItemId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | Order Desk internal order ID. |
| `orderItemId` | string | yes | Order Desk internal order item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryCode": "string",
      "code": "string",
      "deliveryType": "string",
      "fulfillmentMethod": "string",
      "id": "string",
      "metadata": [
        {}
      ],
      "name": "Ava Chen",
      "price": 1,
      "quantity": 1,
      "variationList": [
        {}
      ],
      "weight": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryCode` | string | Item category code. |
| `code` | string | Item SKU or code. |
| `deliveryType` | string | Delivery type. |
| `fulfillmentMethod` | string | Fulfillment method. |
| `id` | string | Order Desk internal order item ID. |
| `metadata` | array<object> | Hidden metadata values. |
| `name` | string | Order item name. |
| `price` | number | Item price. |
| `quantity` | number | Item quantity. |
| `variationList` | array<object> | Variation key-value pairs. |
| `weight` | number | Item weight. |

## Native endpoint

Through the native Order Desk API, this operation is `GET /orders/:orderId/order-items/:orderItemId` (base URL `https://app.orderdesk.me/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-item.md) for the provider-specific parameters and requirements.

