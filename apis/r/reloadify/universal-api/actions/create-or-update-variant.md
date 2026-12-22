# Reloadify: Create Or Update Variant

Creates or updates a product variant in Reloadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-variant/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reloadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-variant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language_id": "string",
    "variant.id": "string",
    "variant.product_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/create-or-update-variant/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language_id": "string",
      "variant.id": "string",
      "variant.product_id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `language_id` | string | yes | Language ID from the Reloadify language resource. |
| `variant.id` | string | yes | Variant identifier. |
| `variant.product_id` | string | yes | Existing product ID for the variant. |
| `variant.title` | string | no | Variant title. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "articleCode": {},
      "createdAt": {},
      "default": true,
      "ean": {},
      "id": "string",
      "mainImage": {},
      "oldPriceExcl": {},
      "oldPriceIncl": {},
      "priceCost": {},
      "priceExcl": {},
      "priceIncl": {},
      "productId": "string",
      "sku": {},
      "stockLevel": {},
      "title": "string",
      "updatedAt": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `articleCode` | object |  |
| `createdAt` | object |  |
| `default` | boolean |  |
| `ean` | object |  |
| `id` | string |  |
| `mainImage` | object |  |
| `oldPriceExcl` | object |  |
| `oldPriceIncl` | object |  |
| `priceCost` | object |  |
| `priceExcl` | object |  |
| `priceIncl` | object |  |
| `productId` | string |  |
| `sku` | object |  |
| `stockLevel` | object |  |
| `title` | string |  |
| `updatedAt` | object |  |

## Native endpoint

Through the native Reloadify API, this operation is `PUT /v2/languages/:language_id/variants` (base URL `https://api.reloadify.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-variant.md) for the provider-specific parameters and requirements.

