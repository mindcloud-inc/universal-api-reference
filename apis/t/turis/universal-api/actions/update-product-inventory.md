# Turis: Update Product Inventory

Updates product inventory in Turis.

```
POST https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-product-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Turis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-product-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turis/actions/update-product-inventory/run', {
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
      "brandId": 1,
      "ean": "string",
      "hsCode": "string",
      "id": 1,
      "inheritPricesVariantId": "string",
      "name": "Ava Chen",
      "sku": "string",
      "supplier": "string",
      "unitCost": 1,
      "variantId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brandId` | number |  |
| `ean` | string |  |
| `hsCode` | string |  |
| `id` | number |  |
| `inheritPricesVariantId` | string |  |
| `name` | string |  |
| `sku` | string |  |
| `supplier` | string |  |
| `unitCost` | number |  |
| `variantId` | string |  |

## Native endpoint

Through the native Turis API, this operation is `PATCH /api/public/v1/products/bulk/inventory-update` (base URL `https://{{credentials.tenant}}.turis.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product-inventory.md) for the provider-specific parameters and requirements.

