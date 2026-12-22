# Torque: Get Product



```
POST https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Torque `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "productId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/torque/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "productId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `productId` | string | yes | Torque product ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "createdAt": 1,
      "currency": "string",
      "description": "string",
      "id": "string",
      "image": "string",
      "inventory": 1,
      "isSubscription": true,
      "name": "Ava Chen",
      "price": 1,
      "requiresShipping": true,
      "sku": "string",
      "status": "string",
      "tags": [
        "string"
      ],
      "updatedAt": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `description` | string |  |
| `id` | string |  |
| `image` | string |  |
| `inventory` | number |  |
| `isSubscription` | boolean |  |
| `name` | string |  |
| `price` | number |  |
| `requiresShipping` | boolean |  |
| `sku` | string |  |
| `status` | string |  |
| `tags` | array<string> |  |
| `updatedAt` | number |  |

## Native endpoint

Through the native Torque API, this operation is `GET /products/:productId` (base URL `https://app.torque.fi/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

