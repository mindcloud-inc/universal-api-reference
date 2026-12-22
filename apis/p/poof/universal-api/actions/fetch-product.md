# Poof: Fetch Product

Retrieves product details from the Poof API.

```
POST https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Poof `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "product_id": "e098921c-9db2-4796"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/poof/actions/fetch-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "product_id": "e098921c-9db2-4796"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `product_id` | string | yes | Product identifier. Default: `e098921c-9db2-4796`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "image": "string",
      "maxPurchase": "string",
      "minPurchase": "string",
      "price": "string",
      "productId": "string",
      "productName": "Ava Chen",
      "quantity": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `image` | string |  |
| `maxPurchase` | string |  |
| `minPurchase` | string |  |
| `price` | string |  |
| `productId` | string |  |
| `productName` | string |  |
| `quantity` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Poof API, this operation is `POST /fetch_product` (base URL `https://www.poof.io/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-product.md) for the provider-specific parameters and requirements.

