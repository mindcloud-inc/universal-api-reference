# Goody: List Products

Retrieves active products from Goody.

```
POST https://connect.mindcloud.co/v2/universal/apps/goody/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Goody `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goody/actions/list-products/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goody/actions/list-products/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `useCustomCatalog` | boolean | no | Limit to custom catalog only (for approved API partners) |
| `countryCode` | string | no | Filter by a specific shipping country code Default: `US`. |
| `customCatalogShowInactive` | boolean | no | Show inactive products in the custom catalog. Only for Commerce API customers with a custom catalog. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attributes": [
        "string"
      ],
      "brand": {
        "brand_values": [
          "string"
        ],
        "free_shipping_minimum": "string",
        "id": "string",
        "name": "Ava Chen",
        "shipping_price": 1
      },
      "id": "string",
      "images": [
        "string"
      ],
      "name": "Ava Chen",
      "price": 1,
      "price_is_variable": true,
      "recipient_description": "string",
      "restricted_states": [
        "string"
      ],
      "status": "string",
      "subtitle": "string",
      "subtitle_short": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "variant_groups": [
        "string"
      ],
      "variants": {
        "id": "string",
        "image_large": "string",
        "name": "Ava Chen",
        "subtitle": "string"
      },
      "variants_label": "string",
      "variants_num_selectable": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attributes` | array<string> |  |
| `brand` | object |  |
| `brand.brand_values` | array<string> |  |
| `brand.free_shipping_minimum` | string |  |
| `brand.id` | string |  |
| `brand.name` | string |  |
| `brand.shipping_price` | number |  |
| `id` | string |  |
| `images` | array<string> |  |
| `name` | string |  |
| `price` | number |  |
| `price_is_variable` | boolean |  |
| `recipient_description` | string |  |
| `restricted_states` | array<string> |  |
| `status` | string |  |
| `subtitle` | string |  |
| `subtitle_short` | string |  |
| `updated_at` | date |  |
| `variant_groups` | array<string> |  |
| `variants` | array<object> |  |
| `variants_label` | string |  |
| `variants_num_selectable` | number |  |
| `variants.id` | string |  |
| `variants.image_large` | string |  |
| `variants.name` | string |  |
| `variants.subtitle` | string |  |

## Native endpoint

Through the native Goody API, this operation is `GET /v1/products` (base URL `https://api.ongoody.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

