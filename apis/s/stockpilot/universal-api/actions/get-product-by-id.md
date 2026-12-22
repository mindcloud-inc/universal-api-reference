# Stockpilot: Get Product by ID

Retrieves a product from Stockpilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-product-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-product-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "660724"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-product-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "660724"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Internal product ID Example: `660724`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "brand": 1,
      "category": 1,
      "description": "string",
      "image_url": "https://example.com",
      "is_active": true,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `brand` | number | Brand ID |
| `category` | number | Category ID |
| `description` | string | Product description |
| `image_url` | string | Product image URL |
| `is_active` | boolean | Whether the product is active |
| `title` | string | Product title |

## Native endpoint

Through the native Stockpilot API, this operation is `GET /products/get` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-by-id.md) for the provider-specific parameters and requirements.

