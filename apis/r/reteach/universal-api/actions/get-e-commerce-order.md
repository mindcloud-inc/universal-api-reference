# Reteach: Get E-Commerce Order



```
POST https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-e-commerce-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reteach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-e-commerce-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reteach/actions/get-e-commerce-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The id of the e-commerce order. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "committedAt": "string",
      "courses": [
        {}
      ],
      "customer": {},
      "id": "string",
      "number": "string",
      "quantity": 1,
      "totalAmount": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `committedAt` | string |  |
| `courses` | array<object> |  |
| `customer` | object |  |
| `id` | string |  |
| `number` | string |  |
| `quantity` | number |  |
| `totalAmount` | number |  |
| `url` | string |  |

## Native endpoint

Through the native Reteach API, this operation is `GET /v1/order/{orderId}` (base URL `https://api.reteach.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-e-commerce-order.md) for the provider-specific parameters and requirements.

