# Rye: Lookup Product

Finds a product in Rye by URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/rye/actions/lookup-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rye `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rye/actions/lookup-product/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rye/actions/lookup-product/run', {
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
| `url` | string | yes | The product URL to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availability": "string",
      "brand": "string",
      "description": "string",
      "id": "string",
      "images": [
        {}
      ],
      "isPurchasable": true,
      "name": "Ava Chen",
      "price": {},
      "sku": "string",
      "url": "https://example.com",
      "variantDimensions": [
        {}
      ],
      "variants": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availability` | string |  |
| `brand` | string |  |
| `description` | string |  |
| `id` | string |  |
| `images` | array<object> |  |
| `isPurchasable` | boolean |  |
| `name` | string |  |
| `price` | object |  |
| `sku` | string |  |
| `url` | string |  |
| `variantDimensions` | array<object> |  |
| `variants` | array<object> |  |

## Native endpoint

Through the native Rye API, this operation is `GET /api/v1/products/lookup` (base URL `https://staging.api.rye.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/lookup-product.md) for the provider-specific parameters and requirements.

