# Shopkit: List Orders

Retrieves orders from Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/list-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/list-orders/run', {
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
      "client": {},
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "hash": "string",
      "id": 1,
      "paid": true,
      "payment": {},
      "permalink": "https://example.com",
      "products": [
        {}
      ],
      "shipping": {},
      "status": 1,
      "status_alias": "string",
      "subtotal": 1,
      "total": 1,
      "update_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `client` | object |  |
| `created_at` | date |  |
| `currency` | string |  |
| `hash` | string |  |
| `id` | number |  |
| `paid` | boolean |  |
| `payment` | object |  |
| `permalink` | string |  |
| `products` | array<object> |  |
| `shipping` | object |  |
| `status` | number |  |
| `status_alias` | string |  |
| `subtotal` | number |  |
| `total` | number |  |
| `update_at` | date |  |

## Native endpoint

Through the native Shopkit API, this operation is `GET /order` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

