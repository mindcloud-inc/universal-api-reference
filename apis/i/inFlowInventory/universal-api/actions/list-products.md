# inFlow Inventory: List Products

Retrieves product records from inFlow Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a inFlow Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-products/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/inFlowInventory/actions/list-products/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "autoAssemble": true,
      "categoryId": "string",
      "description": "string",
      "height": "string",
      "isActive": true,
      "isManufacturable": true,
      "itemType": "string",
      "lastModifiedById": "string",
      "lastModifiedDateTime": "2026-05-07T12:00:00.000Z",
      "lastVendorId": "string",
      "length": "string",
      "name": "Ava Chen",
      "productId": "string",
      "purchasingUom": {
        "name": "Ava Chen"
      },
      "salesUom": {
        "name": "Ava Chen"
      },
      "sku": "string",
      "standardUomName": "Ava Chen",
      "timestamp": "string",
      "trackExpiry": true,
      "trackLots": true,
      "trackSerials": true,
      "weight": "string",
      "width": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoAssemble` | boolean |  |
| `categoryId` | string |  |
| `description` | string |  |
| `height` | string |  |
| `isActive` | boolean |  |
| `isManufacturable` | boolean |  |
| `itemType` | string |  |
| `lastModifiedById` | string |  |
| `lastModifiedDateTime` | date |  |
| `lastVendorId` | string |  |
| `length` | string |  |
| `name` | string |  |
| `productId` | string |  |
| `purchasingUom.name` | string |  |
| `salesUom.name` | string |  |
| `sku` | string |  |
| `standardUomName` | string |  |
| `timestamp` | string |  |
| `trackExpiry` | boolean |  |
| `trackLots` | boolean |  |
| `trackSerials` | boolean |  |
| `weight` | string |  |
| `width` | string |  |

## Native endpoint

Through the native inFlow Inventory API, this operation is `GET /products` (base URL `https://cloudapi.inflowinventory.com/{{credentials.companyId}}`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

