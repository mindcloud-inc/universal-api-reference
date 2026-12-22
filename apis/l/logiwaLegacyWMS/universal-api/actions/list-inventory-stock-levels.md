# Logiwa Legacy WMS: List Inventory Stock Levels

By using this endpoint, the users can obtain their current inventories based on the locations and also they may obtain some attributes such as Lot Number, and Expiration Date. The data obtained from this endpoint is raw data, the users may calculate the stock according to their logic.

```
POST https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory-stock-levels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Logiwa Legacy WMS `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory-stock-levels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "warehouseID": "string",
    "depoID": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/logiwaLegacyWMS/actions/list-inventory-stock-levels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "warehouseID": "string",
      "depoID": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `brand` | string | no |  |
| `itemGroup` | string | no |  |
| `location` | string | no |  |
| `lotNumber` | string | no |  |
| `warehouseID` | string | yes |  |
| `itemCode` | string | no |  |
| `depoID` | string | yes |  |
| `expirationDate` | string | no |  |
| `isDamaged` | boolean | no |  |
| `isLocked` | boolean | no |  |
| `isPickable` | boolean | no |  |
| `lastModifiedDateEnd` | string | no |  |
| `lastModifiedDateStart` | string | no |  |
| `locationZone` | string | no |  |
| `openToSales` | boolean | no |  |
| `packType` | string | no |  |
| `pickingType` | string | no |  |
| `productionDate` | string | no |  |
| `quarantineReason` | string | no |  |
| `stockReferenceNo` | string | no |  |
| `suitabilityReason` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Logiwa Legacy WMS API returns.

## Native endpoint

Through the native Logiwa Legacy WMS API, this operation is `POST en/api/IntegrationApi/GetAvailableStockInfo` (base URL `https://{{credentials.uRL}}.logiwa.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-inventory-stock-levels.md) for the provider-specific parameters and requirements.

