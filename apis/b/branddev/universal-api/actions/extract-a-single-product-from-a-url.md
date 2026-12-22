# Brand.dev: Extract a Single Product from a URL

Extracts product data from a URL using Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-a-single-product-from-a-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-a-single-product-from-a-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-a-single-product-from-a-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Product page URL to extract product data from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "isProductPage": true,
      "platform": "string",
      "product": {
        "billingFrequency": "string",
        "category": "string",
        "currency": "string",
        "description": "string",
        "features": [
          [
            "string"
          ]
        ],
        "images": [
          [
            "string"
          ]
        ],
        "imageUrl": "https://example.com",
        "name": "Ava Chen",
        "price": 1,
        "pricingModel": "string",
        "tags": [
          [
            "string"
          ]
        ],
        "targetAudience": [
          [
            "string"
          ]
        ],
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `isProductPage` | boolean |  |
| `platform` | string |  |
| `product` | object |  |
| `product.billingFrequency` | string |  |
| `product.category` | string |  |
| `product.currency` | string |  |
| `product.description` | string |  |
| `product.features[]` | array<string> |  |
| `product.images[]` | array<string> |  |
| `product.imageUrl` | string |  |
| `product.name` | string |  |
| `product.price` | number |  |
| `product.pricingModel` | string |  |
| `product.tags[]` | array<string> |  |
| `product.targetAudience[]` | array<string> |  |
| `product.url` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `POST /brand/ai/product` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-a-single-product-from-a-url.md) for the provider-specific parameters and requirements.

