# Fiddle: Find Purchase Order by ID

Finds a purchase order in Fiddle by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-purchase-order-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fiddle `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-purchase-order-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fiddle/actions/find-purchase-order-by-id/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "purchaseOrder": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "id": "string",
        "notes": "string",
        "purchaseOrderNumber": "string",
        "status": "string",
        "supplier": {
          "id": "string",
          "name": "Ava Chen"
        },
        "supplierId": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `purchaseOrder` | object |  |
| `purchaseOrder.createdAt` | date |  |
| `purchaseOrder.id` | string |  |
| `purchaseOrder.notes` | string |  |
| `purchaseOrder.purchaseOrderNumber` | string |  |
| `purchaseOrder.status` | string |  |
| `purchaseOrder.supplier` | object |  |
| `purchaseOrder.supplier.id` | string |  |
| `purchaseOrder.supplier.name` | string |  |
| `purchaseOrder.supplierId` | string |  |
| `purchaseOrder.updatedAt` | date |  |

## Native endpoint

Through the native Fiddle API, this operation is `GET /purchase-orders/:purchaseOrderId` (base URL `https://fiddle.io/rest/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-purchase-order-by-id.md) for the provider-specific parameters and requirements.

