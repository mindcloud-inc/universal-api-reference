# Keysender: Get Product By SKU

Retrieves a product from Keysender by SKU.

```
POST https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-product-by-sku/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Keysender `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-product-by-sku/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/keysender/actions/get-product-by-sku/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sku` | string | yes | The product SKU. |
| `additionalInformation` | boolean | no | Include expanded product information when true. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "description": "string",
      "developer": "string",
      "id": "string",
      "name": "Ava Chen",
      "publisher": "string",
      "purchasePrice": 1,
      "qty": 1,
      "regularPrice": 1,
      "releaseDate": "string",
      "sku": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Product currency. |
| `description` | string | Product description. |
| `developer` | string | Product developer. |
| `id` | string | Product identifier. |
| `name` | string | Product name. |
| `publisher` | string | Product publisher. |
| `purchasePrice` | number | Purchase price. |
| `qty` | number | Available stock quantity. |
| `regularPrice` | number | Regular catalog price. |
| `releaseDate` | string | Release date text from the provider. |
| `sku` | string | Product SKU. |
| `type` | string | Product type. |
| `updatedAt` | date | UTC timestamp for the last product update. |

## Native endpoint

Through the native Keysender API, this operation is `GET /catalog/products/:sku` (base URL `https://panel.keysender.co.uk/api/v1.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-by-sku.md) for the provider-specific parameters and requirements.

