# Botbaba: Get Product



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-product/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-product/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/get-product/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | The product identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": 1,
      "botName": "Ava Chen",
      "categories": [
        1
      ],
      "description": "string",
      "displayDiscountPer": 1,
      "displayPrice": 1,
      "foodType": "string",
      "id": 1,
      "image": "string",
      "isActive": true,
      "isSpicy": true,
      "price": 1,
      "productName": "Ava Chen",
      "sku": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | number |  |
| `botName` | string |  |
| `categories` | array<number> |  |
| `description` | string |  |
| `displayDiscountPer` | number |  |
| `displayPrice` | number |  |
| `foodType` | string |  |
| `id` | number |  |
| `image` | string |  |
| `isActive` | boolean |  |
| `isSpicy` | boolean |  |
| `price` | number |  |
| `productName` | string |  |
| `sku` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Botbaba API, this operation is `GET /api/GetProductById` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product.md) for the provider-specific parameters and requirements.

