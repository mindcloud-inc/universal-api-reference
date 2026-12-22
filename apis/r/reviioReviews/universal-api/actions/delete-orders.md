# Revi.io Reviews: Delete Orders

Deletes orders from Revi.io Reviews.

```
POST https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/delete-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Revi.io Reviews `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/delete-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orders[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reviioReviews/actions/delete-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orders[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orders[]` | array<object> | yes | Array of orders to delete using delete=1. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "order_count": 1,
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `order_count` | number | Number of deleted orders processed by Revi. |
| `success` | boolean | Whether the delete payload was accepted. |

## Native endpoint

Through the native Revi.io Reviews API, this operation is `POST /orders` (base URL `https://api.revi.io/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-orders.md) for the provider-specific parameters and requirements.

