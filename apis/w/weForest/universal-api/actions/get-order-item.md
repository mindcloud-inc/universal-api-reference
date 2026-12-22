# WeForest: Get order item

Retrieves a tree-planting order item from WeForest.

```
POST https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-order-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a WeForest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-order-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/weForest/actions/get-order-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "itemId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | number | yes | Order identifier from WeForest. |
| `itemId` | number | yes | Order item identifier from WeForest. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "orderId": 1,
      "product": {},
      "quantity": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | number |  |
| `orderId` | number |  |
| `product` | object |  |
| `quantity` | number |  |

## Native endpoint

Through the native WeForest API, this operation is `GET /trees/:orderId/items/:itemId` (base URL `https://api.weforest.org`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-item.md) for the provider-specific parameters and requirements.

