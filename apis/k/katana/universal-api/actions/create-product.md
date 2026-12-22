# Katana: Create Product

Creates a new product in Katana.

```
POST https://connect.mindcloud.co/v2/universal/apps/katana/actions/create-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Katana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/katana/actions/create-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "variants[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/katana/actions/create-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "variants[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `name` | string | yes |  |
| `uom` | string | no |  |
| `categoryName` | string | no |  |
| `isSellable` | boolean | no |  |
| `isProducible` | boolean | no |  |
| `isPurchasable` | boolean | no |  |
| `isAutoAssembly` | boolean | no |  |
| `defaultSupplierId` | number | no |  |
| `additionalInfo` | string | no |  |
| `batchTracked` | boolean | no |  |
| `serialTracked` | boolean | no |  |
| `operationsInSequence` | boolean | no |  |
| `purchaseUom` | string | no |  |
| `purchaseUomConversionRate` | number | no |  |
| `leadTime` | number | no |  |
| `minimumOrderQuantity` | number | no |  |
| `configs[]` | array<object> | no |  |
| `configs[].name` | string | no |  |
| `configs[].values[]` | array<string> | no |  |
| `customFieldCollectionId` | number | no |  |
| `variants[]` | array<object> | yes |  |
| `variants[].sku` | string | no |  |
| `variants[].purchasePrice` | number | no |  |
| `variants[].salesPrice` | number | no |  |
| `variants[].configAttributes[]` | array<object> | no |  |
| `variants[].configAttributes[].configName` | string | no |  |
| `variants[].configAttributes[].configValue` | string | no |  |
| `variants[].internalBarcode` | string | no |  |
| `variants[].registeredBarcode` | string | no |  |
| `variants[].supplierItemCodes[]` | array<string> | no |  |
| `variants[].customFields[]` | array<object> | no |  |
| `variants[].customFields[].fieldName` | string | no |  |
| `variants[].customFields[].fieldValue` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalInfo": "string",
      "batchTracked": true,
      "categoryName": "Ava Chen",
      "configs": [
        {
          "id": 1,
          "name": "Ava Chen",
          "productId": 1,
          "values": [
            "string"
          ]
        }
      ],
      "createdAt": "string",
      "customFieldCollectionId": 1,
      "defaultSupplierId": 1,
      "id": 1,
      "isAutoAssembly": true,
      "isProducible": true,
      "isPurchasable": true,
      "isSellable": true,
      "name": "Ava Chen",
      "operationsInSequence": true,
      "purchaseUom": "string",
      "purchaseUomConversionRate": 1,
      "serialTracked": true,
      "type": "string",
      "uom": "string",
      "updatedAt": "string",
      "variants": [
        {
          "configAttributes": [
            {
              "configName": "Ava Chen",
              "configValue": "string"
            }
          ],
          "createdAt": "string",
          "customFields": [
            {
              "fieldName": "Ava Chen",
              "fieldValue": "string"
            }
          ],
          "id": 1,
          "internalBarcode": "string",
          "leadTime": 1,
          "minimumOrderQuantity": 1,
          "productId": 1,
          "purchasePrice": 1,
          "registeredBarcode": "string",
          "salesPrice": 1,
          "sku": "string",
          "supplierItemCodes": [
            "string"
          ],
          "type": "string",
          "updatedAt": "string"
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
| `additionalInfo` | string |  |
| `batchTracked` | boolean |  |
| `categoryName` | string |  |
| `configs` | array<object> |  |
| `configs[].id` | number |  |
| `configs[].name` | string |  |
| `configs[].productId` | number |  |
| `configs[].values` | array<string> |  |
| `createdAt` | string |  |
| `customFieldCollectionId` | number |  |
| `defaultSupplierId` | number |  |
| `id` | number |  |
| `isAutoAssembly` | boolean |  |
| `isProducible` | boolean |  |
| `isPurchasable` | boolean |  |
| `isSellable` | boolean |  |
| `name` | string |  |
| `operationsInSequence` | boolean |  |
| `purchaseUom` | string |  |
| `purchaseUomConversionRate` | number |  |
| `serialTracked` | boolean |  |
| `type` | string |  |
| `uom` | string |  |
| `updatedAt` | string |  |
| `variants` | array<object> |  |
| `variants[].configAttributes` | array<object> |  |
| `variants[].configAttributes[].configName` | string |  |
| `variants[].configAttributes[].configValue` | string |  |
| `variants[].createdAt` | string |  |
| `variants[].customFields` | array<object> |  |
| `variants[].customFields[].fieldName` | string |  |
| `variants[].customFields[].fieldValue` | string |  |
| `variants[].id` | number |  |
| `variants[].internalBarcode` | string |  |
| `variants[].leadTime` | number |  |
| `variants[].minimumOrderQuantity` | number |  |
| `variants[].productId` | number |  |
| `variants[].purchasePrice` | number |  |
| `variants[].registeredBarcode` | string |  |
| `variants[].salesPrice` | number |  |
| `variants[].sku` | string |  |
| `variants[].supplierItemCodes` | array<string> |  |
| `variants[].type` | string |  |
| `variants[].updatedAt` | string |  |

## Native endpoint

Through the native Katana API, this operation is `POST /products` (base URL `https://api.katanamrp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-product.md) for the provider-specific parameters and requirements.

