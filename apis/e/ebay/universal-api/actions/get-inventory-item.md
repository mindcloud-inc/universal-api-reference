# eBay: Get Inventory Item



```
POST https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-inventory-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eBay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-inventory-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ebay/actions/get-inventory-item/run', {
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
| `sku` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availability": {
        "shipToLocationAvailability": {
          "allocationByFormat": {
            "auction": 1,
            "fixedPrice": 1
          },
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
| `availability.shipToLocationAvailability.allocationByFormat.auction` | number |  |
| `availability.shipToLocationAvailability.allocationByFormat.fixedPrice` | number |  |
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

Through the native eBay API, this operation is `GET sell/inventory/v1/inventory_item/:sku` (base URL `https://api.ebay.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-item.md) for the provider-specific parameters and requirements.

