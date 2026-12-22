# Kladana: List Product Variants

Lists product variants in your Kladana account.

```
POST https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-product-variants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kladana `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-product-variants/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kladana/actions/list-product-variants/run', {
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
      "characteristics": [
        {}
      ],
      "code": "string",
      "created": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "externalCode": "string",
      "id": "string",
      "meta": {},
      "name": "Ava Chen",
      "pathName": "Ava Chen",
      "product": {},
      "salePrices": [
        {}
      ],
      "shared": true,
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean | Whether the variant is archived. |
| `article` | string | Variant article or SKU. |
| `barcodes` | array<object> | Variant barcodes. |
| `buyPrice` | object | Buy price. |
| `characteristics` | array<object> | Variant characteristics. |
| `code` | string | Internal code. |
| `created` | date | Creation timestamp. |
| `description` | string | Variant description. |
| `externalCode` | string | External code. |
| `id` | string | Variant UUID. |
| `meta` | object | Kladana metadata reference. |
| `name` | string | Variant name. |
| `pathName` | string | Folder path name. |
| `product` | object | Parent product reference. |
| `salePrices` | array<object> | Sale prices. |
| `shared` | boolean | Whether the variant is shared. |
| `updated` | date | Last update timestamp. |

## Native endpoint

Through the native Kladana API, this operation is `GET /entity/variant` (base URL `https://api.kladana.com/api/remap/1.2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-product-variants.md) for the provider-specific parameters and requirements.

