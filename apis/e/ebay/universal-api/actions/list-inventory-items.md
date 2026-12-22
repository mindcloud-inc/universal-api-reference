# eBay: List Inventory Items



```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-items/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/list-inventory-items/run', {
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
      "availability": {
        "shipToLocationAvailability": {
          "quantity": 1
        }
      },
      "condition": "string",
      "conditionDescription": "string",
      "locale": "string",
      "product": {
        "brand": "string",
        "description": "string",
        "imageUrls": [
          "https://example.com"
        ],
        "mpn": "string",
        "subtitle": "string",
        "title": "string"
      },
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availability.shipToLocationAvailability.quantity` | number |  |
| `condition` | string |  |
| `conditionDescription` | string |  |
| `locale` | string |  |
| `product.brand` | string |  |
| `product.description` | string |  |
| `product.imageUrls[]` | string |  |
| `product.mpn` | string |  |
| `product.subtitle` | string |  |
| `product.title` | string |  |
| `sku` | string |  |

## Native endpoint

Through the native eBay API, this operation is `GET sell/inventory/v1/inventory_item` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-inventory-items.md) for the provider-specific parameters and requirements.

