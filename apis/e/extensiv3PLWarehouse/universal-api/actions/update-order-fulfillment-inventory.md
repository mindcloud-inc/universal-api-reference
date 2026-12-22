# Extensiv 3PL Warehouse: Update Order Fulfillment Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-fulfillment-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-fulfillment-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "etag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-fulfillment-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "etag": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | list<number> | yes | Extensiv order identifier. |
| `etag` | string | yes | Current order ETag from the corresponding GET request, used for optimistic concurrency. |
| `fulfillInvShippingAndHandling` | number | no | Shipping and handling amount for fulfillment invoicing. |
| `fulfillInvTax` | number | no | Tax amount for fulfillment invoicing. |
| `fulfillInvDiscountCode` | string | no | Discount code for fulfillment invoicing. |
| `fulfillInvDiscountAmount` | number | no | Discount amount for fulfillment invoicing. |
| `fulfillInvGiftMessage` | string | no | Gift message for fulfillment invoicing. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Extensiv 3PL Warehouse API returns.

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /orders/:order_id/fulfillinv` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-fulfillment-inventory.md) for the provider-specific parameters and requirements.

