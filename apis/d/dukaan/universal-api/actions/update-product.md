# Dukaan: Update Product

Updates an existing product in Dukaan.

```
POST https://connect.mindcloud.co/v2/universal/apps/dukaan/actions/update-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dukaan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dukaan/actions/update-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storeUuid": "your-store-uuid",
    "productUuid": "product-uuid"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dukaan/actions/update-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storeUuid": "your-store-uuid",
      "productUuid": "product-uuid"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storeUuid` | string | yes | Dukaan store UUID from developer settings. Example: `your-store-uuid`. |
| `productUuid` | string | yes | Dukaan product UUID. Example: `product-uuid`. |
| `name` | string | no | Product name. Example: `Updated Product Name`. |
| `sellingPrice` | number | no | Product selling price. Example: `500`. |
| `originalPrice` | number | no | Product original price. Example: `600`. |
| `description` | string | no | Product description HTML. Example: `Updated product description`. |
| `categories[]` | array<number> | no | Category IDs for the product. |
| `skus[]` | array<object> | no | SKU objects for product variants. |
| `inStock` | boolean | no | Whether the product is in stock. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "all_images": [
        "string"
      ],
      "base_qty": 1,
      "categories_data": [
        {}
      ],
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "image": "string",
      "in_stock": true,
      "inventory_quantity": 1,
      "is_active": true,
      "name": "Ava Chen",
      "original_price": 1,
      "selling_price": 1,
      "slug": "string",
      "unit": "string",
      "uuid": "string",
      "web_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `all_images` | array<string> | Product image URLs |
| `base_qty` | number | Base quantity |
| `categories_data` | array<object> | Associated categories |
| `created_at` | date | Creation timestamp |
| `id` | number | Dukaan product ID |
| `image` | string | Primary image URL |
| `in_stock` | boolean | Whether the product is in stock |
| `inventory_quantity` | number | Available inventory quantity |
| `is_active` | boolean | Whether the product is active |
| `name` | string | Product name |
| `original_price` | number | Original price |
| `selling_price` | number | Selling price |
| `slug` | string | Product slug |
| `unit` | string | Product unit |
| `uuid` | string | Dukaan product UUID |
| `web_url` | string | Storefront product URL |

## Native endpoint

Through the native Dukaan API, this operation is `PATCH api/product/seller/:storeUuid/product/:productUuid/v2/` (base URL `https://api.mydukaan.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product.md) for the provider-specific parameters and requirements.

