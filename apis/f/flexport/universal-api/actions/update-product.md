# Flexport: Update Product

Updates an existing product in Flexport.

```
POST https://connect.mindcloud.co/v2/universal/apps/flexport/actions/update-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flexport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flexport/actions/update-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "prod_12345"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flexport/actions/update-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "prod_12345"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique Flexport product ID to update. Example: `prod_12345`. |
| `name` | string | no | Product name. Example: `Organic Cotton T-Shirt`. |
| `sku` | string | no | Product SKU. Example: `SKU-1001`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Product description. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archivedAt": "2026-05-07T12:00:00.000Z",
      "classifications": [
        {}
      ],
      "clientVerified": true,
      "countryOfOrigin": "string",
      "description": "string",
      "hsCodes": [
        {}
      ],
      "id": 1,
      "name": "Ava Chen",
      "productCategory": "string",
      "productProperties": [
        {}
      ],
      "sku": "string",
      "suppliers": [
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
| `archivedAt` | date |  |
| `classifications` | array<object> |  |
| `clientVerified` | boolean |  |
| `countryOfOrigin` | string |  |
| `description` | string |  |
| `hsCodes` | array<object> |  |
| `id` | number |  |
| `name` | string |  |
| `productCategory` | string |  |
| `productProperties` | array<object> |  |
| `sku` | string |  |
| `suppliers` | array<object> |  |

## Native endpoint

Through the native Flexport API, this operation is `PATCH /products/:id` (base URL `https://api.flexport.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product.md) for the provider-specific parameters and requirements.

