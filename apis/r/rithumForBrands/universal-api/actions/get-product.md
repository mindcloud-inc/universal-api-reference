# Rithum for Brands: Get Product



```
POST https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rithum for Brands `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rithumForBrands/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@odata": {
        "context": "string"
      },
      "aliasType": "string",
      "asin": {},
      "blockComment": {},
      "blockedDateUtc": {},
      "blockedFromAdvertisingDateUtc": {},
      "brand": {},
      "bundleType": "string",
      "buyItNowPrice": {},
      "classification": {},
      "condition": {},
      "copyToAliases": {},
      "copyToChildren": {},
      "cost": {},
      "createDateUtc": "string",
      "description": {},
      "ean": {},
      "estimatedShippingCost": {},
      "flag": "string",
      "flagDescription": {},
      "harmonizedCode": {},
      "height": {},
      "id": 1,
      "infiniteQuantity": true,
      "isAvailableInStore": true,
      "isBlocked": true,
      "isBlockedFromAdvertising": true,
      "isbn": {},
      "isDisplayInStore": true,
      "isExternalQuantityBlocked": true,
      "isInRelationship": true,
      "isParent": true,
      "lastSaleDateUtc": {},
      "length": {},
      "manufacturer": {},
      "margin": {},
      "maxPrice": {},
      "minPrice": {},
      "mpn": {},
      "multipackQuantity": {},
      "openAllocatedQuantity": 1,
      "openAllocatedQuantityPooled": 1,
      "parentProductID": {},
      "parentSku": {},
      "pendingCheckoutQuantity": 1,
      "pendingCheckoutQuantityPooled": 1,
      "pendingPaymentQuantity": 1,
      "pendingPaymentQuantityPooled": 1,
      "pendingShipmentQuantity": 1,
      "pendingShipmentQuantityPooled": 1,
      "productType": "string",
      "profileID": 1,
      "quantitySoldLast14Days": {},
      "quantitySoldLast30Days": {},
      "quantitySoldLast60Days": {},
      "quantitySoldLast7Days": {},
      "quantitySoldLast90Days": {},
      "quantityUpdateDateUtc": "string",
      "receivedDateUtc": {},
      "referenceProductID": {},
      "referenceSku": {},
      "relationshipName": {},
      "reservePrice": {},
      "retailPrice": {},
      "secondChancePrice": {},
      "shortDescription": {},
      "sku": "string",
      "startingPrice": {},
      "storeDescription": {},
      "storePrice": {},
      "storeTitle": {},
      "subtitle": "string",
      "supplierCode": {},
      "supplierName": {},
      "supplierPO": {},
      "taxProductCode": {},
      "title": "string",
      "totalAvailableQuantity": 1,
      "totalQuantity": 1,
      "totalQuantityPooled": 1,
      "upc": {},
      "updateDateUtc": "string",
      "varyBy": {},
      "warehouseLocation": {},
      "warranty": {},
      "weight": {},
      "width": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@odata.context` | string |  |
| `aliasType` | string |  |
| `asin` | object |  |
| `blockComment` | object |  |
| `blockedDateUtc` | object |  |
| `blockedFromAdvertisingDateUtc` | object |  |
| `brand` | object |  |
| `bundleType` | string |  |
| `buyItNowPrice` | object |  |
| `classification` | object |  |
| `condition` | object |  |
| `copyToAliases` | object |  |
| `copyToChildren` | object |  |
| `cost` | object |  |
| `createDateUtc` | string |  |
| `description` | object |  |
| `ean` | object |  |
| `estimatedShippingCost` | object |  |
| `flag` | string |  |
| `flagDescription` | object |  |
| `harmonizedCode` | object |  |
| `height` | object |  |
| `id` | number |  |
| `infiniteQuantity` | boolean |  |
| `isAvailableInStore` | boolean |  |
| `isBlocked` | boolean |  |
| `isBlockedFromAdvertising` | boolean |  |
| `isbn` | object |  |
| `isDisplayInStore` | boolean |  |
| `isExternalQuantityBlocked` | boolean |  |
| `isInRelationship` | boolean |  |
| `isParent` | boolean |  |
| `lastSaleDateUtc` | object |  |
| `length` | object |  |
| `manufacturer` | object |  |
| `margin` | object |  |
| `maxPrice` | object |  |
| `minPrice` | object |  |
| `mpn` | object |  |
| `multipackQuantity` | object |  |
| `openAllocatedQuantity` | number |  |
| `openAllocatedQuantityPooled` | number |  |
| `parentProductID` | object |  |
| `parentSku` | object |  |
| `pendingCheckoutQuantity` | number |  |
| `pendingCheckoutQuantityPooled` | number |  |
| `pendingPaymentQuantity` | number |  |
| `pendingPaymentQuantityPooled` | number |  |
| `pendingShipmentQuantity` | number |  |
| `pendingShipmentQuantityPooled` | number |  |
| `productType` | string |  |
| `profileID` | number |  |
| `quantitySoldLast14Days` | object |  |
| `quantitySoldLast30Days` | object |  |
| `quantitySoldLast60Days` | object |  |
| `quantitySoldLast7Days` | object |  |
| `quantitySoldLast90Days` | object |  |
| `quantityUpdateDateUtc` | string |  |
| `receivedDateUtc` | object |  |
| `referenceProductID` | object |  |
| `referenceSku` | object |  |
| `relationshipName` | object |  |
| `reservePrice` | object |  |
| `retailPrice` | object |  |
| `secondChancePrice` | object |  |
| `shortDescription` | object |  |
| `sku` | string |  |
| `startingPrice` | object |  |
| `storeDescription` | object |  |
| `storePrice` | object |  |
| `storeTitle` | object |  |
| `subtitle` | string |  |
| `supplierCode` | object |  |
| `supplierName` | object |  |
| `supplierPO` | object |  |
| `taxProductCode` | object |  |
| `title` | string |  |
| `totalAvailableQuantity` | number |  |
| `totalQuantity` | number |  |
| `totalQuantityPooled` | number |  |
| `upc` | object |  |
| `updateDateUtc` | string |  |
| `varyBy` | object |  |
| `warehouseLocation` | object |  |
| `warranty` | object |  |
| `weight` | object |  |
| `width` | object |  |

## Native endpoint

Through the native Rithum for Brands API, this operation is `GET Products(:id)` (base URL `https://api.channeladvisor.com/v1/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

