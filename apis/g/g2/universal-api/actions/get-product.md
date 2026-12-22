# G2: Get Product

Retrieves a product from G2.

```
POST https://connect.mindcloud.co/v2/universal/apps/g2/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a G2 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/g2/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/g2/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Product UUID or slug from the G2 API spec. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": {
        "detailDescription": "string",
        "domain": "string",
        "g2Url": "https://example.com",
        "imageUrl": "https://example.com",
        "name": "Ava Chen",
        "pricingTiers": [
          "string"
        ],
        "publicDetailUrl": "https://example.com",
        "reviewCount": 1,
        "slug": "string",
        "starRating": 1,
        "type": "string",
        "writeReviewUrl": "https://example.com"
      },
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes.detailDescription` | string |  |
| `attributes.domain` | string |  |
| `attributes.g2Url` | string |  |
| `attributes.imageUrl` | string |  |
| `attributes.name` | string |  |
| `attributes.pricingTiers[]` | string |  |
| `attributes.publicDetailUrl` | string |  |
| `attributes.reviewCount` | number |  |
| `attributes.slug` | string |  |
| `attributes.starRating` | number |  |
| `attributes.type` | string |  |
| `attributes.writeReviewUrl` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native G2 API, this operation is `GET /api/v2/products/:product_id` (base URL `https://data.g2.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

