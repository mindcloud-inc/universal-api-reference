# Megaventory: List Inventory Levels

Retrieves inventory level records from Megaventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-inventory-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Megaventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-inventory-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/megaventory/actions/list-inventory-levels/run', {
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
| `Filters` | list<object> | no | Megaventory filter rule objects. |
| `ReturnTopNRecords` | number | no | Maximum number of rows Megaventory should return. |
| `ProductID` | number | no | Filter results to a specific Megaventory product ID. |
| `ProductSKU` | string | no | Filter results to a specific product SKU. |
| `ProductCategoryID` | number | no | Filter results to a specific product category ID. |
| `InventoryLocationID` | number | no | Filter results to a specific inventory location ID. |
| `ProductMainSupplierID` | number | no | Filter results to a specific main supplier ID. |
| `includeReferencedObjects` | boolean | no | Ask Megaventory to include related records in the response. |
| `ShowOnlyProductsWithPositiveQty` | boolean | no | Limit results to products with positive stock. |
| `ShowOnlyProductsThanNeedToBeOrdered` | boolean | no | Limit results to products that need reordering. |
| `showDeleted` | boolean | no | Include archived stock records. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "mvProductStockList": [
        {}
      ],
      "ResponseStatus": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `mvProductStockList` | array<object> |  |
| `ResponseStatus` | object |  |

## Native endpoint

Through the native Megaventory API, this operation is `POST /json/reply/InventoryLocationStockGet` (base URL `https://api.megaventory.com/v2017a`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory-levels.md) for the provider-specific parameters and requirements.

