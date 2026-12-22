# Kladana: Get Product

Retrieves a product record from Kladana.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "7944ef04-f831-11e5-7a69-971500188b19"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "7944ef04-f831-11e5-7a69-971500188b19"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Kladana product ID from the Product resource URL. Example: `7944ef04-f831-11e5-7a69-971500188b19`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "article": "string",
      "barcodes": [
        {}
      ],
      "buyPrice": {},
      "code": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "externalCode": "string",
      "id": "string",
      "meta": {},
      "minPrice": {},
      "name": "Ava Chen",
      "pathName": "Ava Chen",
      "productFolder": {},
      "salePrices": [
        {}
      ],
      "shared": true,
      "uom": {},
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the product is archived. |
| `article` | string | Product article or SKU. |
| `barcodes` | array<object> | Product barcodes. |
| `buyPrice` | object | Buy price. |
| `code` | string | Internal code. |
| `created` | date | Creation timestamp. |
| `description` | string | Product description. |
| `externalCode` | string | External code. |
| `id` | string | Product UUID. |
| `meta` | object | Kladana metadata reference. |
| `minPrice` | object | Minimum sale price. |
| `name` | string | Product name. |
| `pathName` | string | Folder path name. |
| `productFolder` | object | Product folder reference. |
| `salePrices` | array<object> | Sale prices. |
| `shared` | boolean | Whether the product is shared. |
| `uom` | object | Unit of measure. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Kladana API, this operation is `GET /entity/product/{id}` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

