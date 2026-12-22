# inFlow Inventory: List Multiple Product Inventory Summaries

Retrieves multiple product inventory summaries from inFlow Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-multiple-product-inventory-summaries/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a inFlow Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-multiple-product-inventory-summaries/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-multiple-product-inventory-summaries/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "imageSmallUrl": "https://example.com",
      "locationId": "string",
      "productId": "string",
      "quantityAnticipated": "string",
      "quantityAvailable": "string",
      "quantityBuildable": "string",
      "quantityExpiring": "string",
      "quantityInTransit": "string",
      "quantityOnHand": "string",
      "quantityOnOrder": "string",
      "quantityOnPurchaseOrder": "string",
      "quantityOnTransferOrder": "string",
      "quantityOnWorkOrder": "string",
      "quantityPicked": "string",
      "quantityReserved": "string",
      "quantityReservedForBuilds": "string",
      "quantityReservedForManufacturing": "string",
      "quantityReservedForSales": "string",
      "quantityReservedForTransfers": "string",
      "rawQuantityAvailable": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `imageSmallUrl` | string |  |
| `locationId` | string |  |
| `productId` | string |  |
| `quantityAnticipated` | string |  |
| `quantityAvailable` | string |  |
| `quantityBuildable` | string |  |
| `quantityExpiring` | string |  |
| `quantityInTransit` | string |  |
| `quantityOnHand` | string |  |
| `quantityOnOrder` | string |  |
| `quantityOnPurchaseOrder` | string |  |
| `quantityOnTransferOrder` | string |  |
| `quantityOnWorkOrder` | string |  |
| `quantityPicked` | string |  |
| `quantityReserved` | string |  |
| `quantityReservedForBuilds` | string |  |
| `quantityReservedForManufacturing` | string |  |
| `quantityReservedForSales` | string |  |
| `quantityReservedForTransfers` | string |  |
| `rawQuantityAvailable` | string |  |

## Native endpoint

Through the native inFlow Inventory API, this operation is `POST /products/summary` (base URL `https://cloudapi.inflowinventory.com/{{credentials.companyId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-multiple-product-inventory-summaries.md) for the provider-specific parameters and requirements.

