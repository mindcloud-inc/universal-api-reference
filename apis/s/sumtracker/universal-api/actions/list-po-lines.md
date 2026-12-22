# Sumtracker: List Purchase Order Lines

Retrieves purchase order lines from Sumtracker.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/list-po-lines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumtracker `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/list-po-lines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "document_type": "string",
    "po_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumtracker/actions/list-po-lines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "document_type": "string",
      "po_id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `document_type` | string | yes | Use `orders` for purchase orders or `stock-transfers` for stock transfers. |
| `po_id` | string | yes | Purchase order or stock transfer ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "results": [
        {
          "product": {
            "name": "Ava Chen",
            "sku": "string",
            "variantName": "Ava Chen",
            "barcode": "string",
            "bundleType": "string",
            "uom": "string",
            "created": "2026-05-07T12:00:00.000Z",
            "updated": "2026-05-07T12:00:00.000Z",
            "wavgLandedCost": "string",
            "notes": "string",
            "imageUrl": "https://example.com",
            "categories": [
              "string"
            ],
            "tags": [
              "string"
            ],
            "id": 1
          },
          "isStockTransfer": true,
          "uom": "string",
          "created": "2026-05-07T12:00:00.000Z",
          "quantity": 1,
          "deliveredQuantity": 1,
          "packSize": 1,
          "moq": 1,
          "cost": "string",
          "shippingCost": "string",
          "lineSubtotal": "string",
          "lineTax": "string",
          "lineTotal": "string",
          "taxRate": "string",
          "notes": "string",
          "supplierSku": "string",
          "id": 1,
          "productId": 1,
          "purchaseOrderId": 1,
          "taxId": {}
        }
      ],
      "count": 1,
      "next": "string",
      "previous": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `results[].product.name` | string |  |
| `results[].product.sku` | string |  |
| `results[].product.variantName` | string |  |
| `results[].product.barcode` | string |  |
| `results[].isStockTransfer` | boolean |  |
| `results[].product.bundleType` | string |  |
| `results[].uom` | string |  |
| `results[].product.uom` | string |  |
| `results[].created` | date |  |
| `results[].product.created` | date |  |
| `results[].product.updated` | date |  |
| `results[].quantity` | number |  |
| `results[].deliveredQuantity` | number |  |
| `results[].packSize` | number |  |
| `results[].moq` | number |  |
| `results[].cost` | string |  |
| `results[].shippingCost` | string |  |
| `results[].lineSubtotal` | string |  |
| `results[].lineTax` | string |  |
| `results[].lineTotal` | string |  |
| `results[].taxRate` | string |  |
| `results[].product.wavgLandedCost` | string |  |
| `results[].notes` | string |  |
| `results[].product.notes` | string |  |
| `results[].product.imageUrl` | string |  |
| `results[].product.categories[]` | string |  |
| `results[].product.tags[]` | string |  |
| `results[].supplierSku` | string |  |
| `results[].id` | number |  |
| `results[].productId` | number |  |
| `results[].purchaseOrderId` | number |  |
| `results[].taxId` | object |  |
| `results[].product.id` | number |  |
| `count` | number |  |
| `next` | string |  |
| `previous` | object |  |

## Native endpoint

Through the native Sumtracker API, this operation is `GET /api/version/2025-03/purchases/:document_type/:po_id/lines/` (base URL `https://inventory-api.sumtracker.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-po-lines.md) for the provider-specific parameters and requirements.

