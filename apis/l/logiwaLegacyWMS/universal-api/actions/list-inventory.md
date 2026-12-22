# Logiwa Legacy WMS: List Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logiwa Legacy WMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory/run', {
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
| `channelID` | string | no |  |
| `depositorDescription` | string | no |  |
| `pageSize` | string | no |  |
| `selectedPageIndex` | string | no |  |
| `code` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableStockQty": 1,
      "brand": "string",
      "channelDescription": "string",
      "channelID": 1,
      "channelInventoryAmount": 1,
      "channelIsActive": true,
      "channelIsDropShip": true,
      "channelIsExported": true,
      "channelIsNotIncludeInOrder": true,
      "channelItemNumber": "string",
      "channelMasterSellerSku": "string",
      "channelSellerSku": "string",
      "channelUnitPrice": 1,
      "closeToSaleQuantity": 1,
      "code": "string",
      "damagedQuantity": 1,
      "depositorDescription": "string",
      "depositorID": 1,
      "description": "string",
      "detailCategoryDescription": {},
      "fnSku": "string",
      "id": 1,
      "inventorySharingPercentage": 1,
      "isKitItem": true,
      "isOutOfStock": true,
      "lastOnhandQuantitySynced": 1,
      "lastQuantitySynced": 1,
      "lastQuantitySyncedDate": {},
      "lastQuantitySyncedDateEnd": {},
      "lastQuantitySyncedDateStart": {},
      "mainCategoryDescription": {},
      "masterChannelItemNumber": "string",
      "orderQty": 1,
      "pageCount": 1,
      "pageSize": 1,
      "recordCount": 1,
      "selectedPageIndex": 1,
      "sellableStock": 1,
      "shareableQty": 1,
      "storeName": "Ava Chen",
      "usableStock": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableStockQty` | number |  |
| `brand` | string |  |
| `channelDescription` | string |  |
| `channelID` | number |  |
| `channelInventoryAmount` | number |  |
| `channelIsActive` | boolean |  |
| `channelIsDropShip` | boolean |  |
| `channelIsExported` | boolean |  |
| `channelIsNotIncludeInOrder` | boolean |  |
| `channelItemNumber` | string |  |
| `channelMasterSellerSku` | string |  |
| `channelSellerSku` | string |  |
| `channelUnitPrice` | number |  |
| `closeToSaleQuantity` | number |  |
| `code` | string |  |
| `damagedQuantity` | number |  |
| `depositorDescription` | string |  |
| `depositorID` | number |  |
| `description` | string |  |
| `detailCategoryDescription` | object |  |
| `fnSku` | string |  |
| `id` | number |  |
| `inventorySharingPercentage` | number |  |
| `isKitItem` | boolean |  |
| `isOutOfStock` | boolean |  |
| `lastOnhandQuantitySynced` | number |  |
| `lastQuantitySynced` | number |  |
| `lastQuantitySyncedDate` | object |  |
| `lastQuantitySyncedDateEnd` | object |  |
| `lastQuantitySyncedDateStart` | object |  |
| `mainCategoryDescription` | object |  |
| `masterChannelItemNumber` | string |  |
| `orderQty` | number |  |
| `pageCount` | number |  |
| `pageSize` | number |  |
| `recordCount` | number |  |
| `selectedPageIndex` | number |  |
| `sellableStock` | number |  |
| `shareableQty` | number |  |
| `storeName` | string |  |
| `usableStock` | number |  |

## Native endpoint

Through the native Logiwa Legacy WMS API, this operation is `POST en/api/IntegrationApi/ListingInventoryReport` (base URL `https://{{credentials.uRL}}.logiwa.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory.md) for the provider-specific parameters and requirements.

