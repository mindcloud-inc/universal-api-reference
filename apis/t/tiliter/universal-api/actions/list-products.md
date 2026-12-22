# Tiliter: List Products

Retrieves products from the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-products/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-products/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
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
      "products": [
        {
          "archetypeId": "string",
          "department": "string",
          "optionalAttributes": [
            "string"
          ],
          "productDescription": "string",
          "productId": "string",
          "productName": "Ava Chen",
          "recognitionEnabled": true,
          "requiredAttributes": [
            "string"
          ]
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `products` | array<object> |  |
| `products[].archetypeId` | string |  |
| `products[].department` | string |  |
| `products[].optionalAttributes` | array |  |
| `products[].productDescription` | string |  |
| `products[].productId` | string |  |
| `products[].productName` | string |  |
| `products[].recognitionEnabled` | boolean |  |
| `products[].requiredAttributes` | array |  |

## Native endpoint

Through the native Tiliter API, this operation is `GET /products/` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

