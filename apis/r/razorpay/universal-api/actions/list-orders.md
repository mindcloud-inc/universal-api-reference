# Razorpay: List Orders

Retrieves all order records from Razorpay.

```
POST https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Razorpay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "count": 1,
      "entity": "string",
      "items": [
        [
          {}
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `entity` | string |  |
| `items[]` | array<object> |  |
| `items[].amount` | number |  |
| `items[].amountDue` | number |  |
| `items[].amountPaid` | object |  |
| `items[].attempts` | number |  |
| `items[].createdAt` | number |  |
| `items[].currency` | string |  |
| `items[].entity` | string |  |
| `items[].id` | string |  |
| `items[].notes` | object |  |
| `items[].notes.source` | string |  |
| `items[].offerId` | object |  |
| `items[].receipt` | string |  |
| `items[].status` | string |  |

## Native endpoint

Through the native Razorpay API, this operation is `GET /v1/orders` (base URL `https://api.razorpay.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

