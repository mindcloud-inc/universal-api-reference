# Brand.dev: Extract Products from a Brand's Website

Extracts product data from a brand website using Brand.dev.

```
POST https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-products-from-a-brands-website/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Brand.dev `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-products-from-a-brands-website/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "domain": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/branddev/actions/extract-products-from-a-brands-website/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "domain": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `domain` | string | yes | Domain name to extract products from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "products": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `products[]` | array<object> |  |
| `products[].billingFrequency` | string |  |
| `products[].category` | string |  |
| `products[].currency` | string |  |
| `products[].description` | string |  |
| `products[].features[]` | array<string> |  |
| `products[].images[]` | array<string> |  |
| `products[].imageUrl` | string |  |
| `products[].name` | string |  |
| `products[].price` | number |  |
| `products[].pricingModel` | string |  |
| `products[].tags[]` | array<string> |  |
| `products[].targetAudience[]` | array<string> |  |
| `products[].url` | string |  |

## Native endpoint

Through the native Brand.dev API, this operation is `POST /brand/ai/products` (base URL `https://api.brand.dev/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/extract-products-from-a-brands-website.md) for the provider-specific parameters and requirements.

