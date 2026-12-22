# Reloadify: Get Product

Retrieves a product from Reloadify.

```
POST https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reloadify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "language_id": "string",
    "product_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reloadify/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "language_id": "string",
      "product_id": "string"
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
| `product_id` | string | yes | Product ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand_id": "string",
      "category_ids": [
        "string"
      ],
      "id": "string",
      "main_image": "string",
      "name": "Ava Chen",
      "price": 1,
      "relevant_product_ids": [
        "string"
      ],
      "short_description": "string",
      "url": "https://example.com",
      "visible": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand_id` | string |  |
| `category_ids` | array<string> |  |
| `id` | string |  |
| `main_image` | string |  |
| `name` | string |  |
| `price` | number |  |
| `relevant_product_ids` | array<string> |  |
| `short_description` | string |  |
| `url` | string |  |
| `visible` | boolean |  |

## Native endpoint

Through the native Reloadify API, this operation is `GET /v2/languages/:language_id/products/:product_id` (base URL `https://api.reloadify.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

