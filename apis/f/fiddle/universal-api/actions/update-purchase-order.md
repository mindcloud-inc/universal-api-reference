# Fiddle: Update Purchase Order

Updates an existing purchase order in Fiddle.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/update-purchase-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/update-purchase-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "purchaseOrderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/update-purchase-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "purchaseOrderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `purchaseOrderId` | string | yes | Purchase order ID |
| `notes` | string | no | Notes |

## Response

```json
{
  "success": true,
  "data": [
    {
      "purchaseOrders": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `purchaseOrders[]` | array<object> |  |
| `purchaseOrders[].createdAt` | date |  |
| `purchaseOrders[].id` | string |  |
| `purchaseOrders[].notes` | string |  |
| `purchaseOrders[].purchaseOrderNumber` | string |  |
| `purchaseOrders[].status` | string |  |
| `purchaseOrders[].supplier` | object |  |
| `purchaseOrders[].supplier.id` | string |  |
| `purchaseOrders[].supplier.name` | string |  |
| `purchaseOrders[].supplierId` | string |  |
| `purchaseOrders[].updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `PUT /purchase-orders` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-purchase-order.md) for the provider-specific parameters and requirements.

