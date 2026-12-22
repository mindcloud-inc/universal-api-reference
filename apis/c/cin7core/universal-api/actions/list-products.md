# Cin7 Core: List Products



```
POST https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cin7 Core `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `ID` | string | no | Returns stock info of a particular product (Default: null) |
| `Name` | string | no | Only return products with product name containing specified name value (Default: null) |
| `Sku` | string | no | Only return products with product sku containing specified sku value (Default: null) |
| `ModifiedSince` | date | no | Only return Products modified since specified date (UTC time) in ISO 8601 format. (Default: null) |
| `IncludeDeprecated` | boolean | no | Returns all Products, including deprecated, if set to true. If set to false or if it is not specified then returns only active (ie. non-deprecated) Products (Default: false) |
| `IncludeBOM` | boolean | no | Include Bill Of Materials information (Default: false) |
| `IncludeSuppliers` | boolean | no | Include Suppliers information (Default: false) |
| `IncludeMovements` | boolean | no | Include Movements information (Default: false) |
| `IncludeAttachments` | boolean | no | Include Attachments information (Default: false) |
| `IncludeReorderLevels` | boolean | no | Include Reorder Levels information (Default: false) |
| `IncludeCustomPrices` | boolean | no | Include Customer specific Prices (Default: false) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalAttribute1": "string",
      "additionalAttribute10": "string",
      "additionalAttribute2": "string",
      "additionalAttribute3": "string",
      "additionalAttribute4": "string",
      "additionalAttribute5": "string",
      "additionalAttribute6": "string",
      "additionalAttribute7": "string",
      "additionalAttribute8": "string",
      "additionalAttribute9": "string",
      "alwaysShowQuantity": 1,
      "assemblyCostEstimationMethod": "string",
      "assemblyInstructionURL": "https://example.com",
      "attachments": [
        "string"
      ],
      "attributeSet": "string",
      "autoAssembly": true,
      "autoDisassembly": true,
      "averageCost": 1,
      "barcode": "string",
      "billOfMaterial": true,
      "billOfMaterialsProducts": [
        "string"
      ],
      "billOfMaterialsServices": [
        "string"
      ],
      "bOMType": "string",
      "brand": "string",
      "cartonHeight": 1,
      "cartonInnerQuantity": 1,
      "cartonLength": 1,
      "cartonQuantity": 1,
      "cartonWidth": 1,
      "category": "string",
      "cOGSAccount": "string",
      "costingMethod": "string",
      "countryOfOrigin": "string",
      "countryOfOriginCode": "string",
      "createdDate": "string",
      "customPrices": [
        "string"
      ],
      "defaultLocation": "string",
      "description": "string",
      "dimensionsUnits": "string",
      "discountRule": "string",
      "dropShipMode": "string",
      "expenseAccount": "string",
      "height": 1,
      "hSCode": "string",
      "id": "string",
      "internalNote": "string",
      "inventoryAccount": "string",
      "lastModifiedOn": "string",
      "length": 1,
      "minimumBeforeReorder": 1,
      "movements": [
        "string"
      ],
      "name": "Ava Chen",
      "pickZones": "string",
      "priceTier1": 1,
      "priceTier10": 1,
      "priceTier2": 1,
      "priceTier3": 1,
      "priceTier4": 1,
      "priceTier5": 1,
      "priceTier6": 1,
      "priceTier7": 1,
      "priceTier8": 1,
      "priceTier9": 1,
      "priceTiers": {
        "tier1": 1,
        "tier10": 1,
        "tier2": 1,
        "tier3": 1,
        "tier4": 1,
        "tier5": 1,
        "tier6": 1,
        "tier7": 1,
        "tier8": 1,
        "tier9": 1
      },
      "purchaseTaxRule": "string",
      "quantityToProduce": 1,
      "reorderLevels": [
        "string"
      ],
      "reorderQuantity": 1,
      "revenueAccount": "string",
      "saleTaxRule": "string",
      "sellable": true,
      "shortDescription": "string",
      "sku": "string",
      "status": "string",
      "stockLocator": "string",
      "suppliers": [
        "string"
      ],
      "tags": "string",
      "type": "string",
      "uom": "string",
      "warrantyName": "Ava Chen",
      "weight": 1,
      "weightUnits": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalAttribute1` | string |  |
| `additionalAttribute10` | string |  |
| `additionalAttribute2` | string |  |
| `additionalAttribute3` | string |  |
| `additionalAttribute4` | string |  |
| `additionalAttribute5` | string |  |
| `additionalAttribute6` | string |  |
| `additionalAttribute7` | string |  |
| `additionalAttribute8` | string |  |
| `additionalAttribute9` | string |  |
| `alwaysShowQuantity` | number |  |
| `assemblyCostEstimationMethod` | string |  |
| `assemblyInstructionURL` | string |  |
| `attachments` | array |  |
| `attributeSet` | string |  |
| `autoAssembly` | boolean |  |
| `autoDisassembly` | boolean |  |
| `averageCost` | number |  |
| `barcode` | string |  |
| `billOfMaterial` | boolean |  |
| `billOfMaterialsProducts` | array |  |
| `billOfMaterialsServices` | array |  |
| `bOMType` | string |  |
| `brand` | string |  |
| `cartonHeight` | number |  |
| `cartonInnerQuantity` | number |  |
| `cartonLength` | number |  |
| `cartonQuantity` | number |  |
| `cartonWidth` | number |  |
| `category` | string |  |
| `cOGSAccount` | string |  |
| `costingMethod` | string |  |
| `countryOfOrigin` | string |  |
| `countryOfOriginCode` | string |  |
| `createdDate` | string |  |
| `customPrices` | array |  |
| `defaultLocation` | string |  |
| `description` | string |  |
| `dimensionsUnits` | string |  |
| `discountRule` | string |  |
| `dropShipMode` | string |  |
| `expenseAccount` | string |  |
| `height` | number |  |
| `hSCode` | string |  |
| `id` | string |  |
| `internalNote` | string |  |
| `inventoryAccount` | string |  |
| `lastModifiedOn` | string |  |
| `length` | number |  |
| `minimumBeforeReorder` | number |  |
| `movements` | array |  |
| `name` | string |  |
| `pickZones` | string |  |
| `priceTier1` | number |  |
| `priceTier10` | number |  |
| `priceTier2` | number |  |
| `priceTier3` | number |  |
| `priceTier4` | number |  |
| `priceTier5` | number |  |
| `priceTier6` | number |  |
| `priceTier7` | number |  |
| `priceTier8` | number |  |
| `priceTier9` | number |  |
| `priceTiers` | object |  |
| `priceTiers.tier1` | number |  |
| `priceTiers.tier10` | number |  |
| `priceTiers.tier2` | number |  |
| `priceTiers.tier3` | number |  |
| `priceTiers.tier4` | number |  |
| `priceTiers.tier5` | number |  |
| `priceTiers.tier6` | number |  |
| `priceTiers.tier7` | number |  |
| `priceTiers.tier8` | number |  |
| `priceTiers.tier9` | number |  |
| `purchaseTaxRule` | string |  |
| `quantityToProduce` | number |  |
| `reorderLevels` | array |  |
| `reorderQuantity` | number |  |
| `revenueAccount` | string |  |
| `saleTaxRule` | string |  |
| `sellable` | boolean |  |
| `shortDescription` | string |  |
| `sku` | string |  |
| `status` | string |  |
| `stockLocator` | string |  |
| `suppliers` | array |  |
| `tags` | string |  |
| `type` | string |  |
| `uom` | string |  |
| `warrantyName` | string |  |
| `weight` | number |  |
| `weightUnits` | string |  |
| `width` | number |  |

## Native endpoint

Through the native Cin7 Core API, this operation is `GET product` (base URL `https://inventory.dearsystems.com/externalapi/v2/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

