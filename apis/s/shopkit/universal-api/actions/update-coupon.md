# Shopkit: Update Coupon

Updates an existing coupon in Shopkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-coupon/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shopkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-coupon/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shopkit/actions/update-coupon/run', {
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
      "active": true,
      "applies_to": "string",
      "applies_to_clients": "string",
      "code": "string",
      "coupon": "string",
      "created_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "limit": 1,
      "orders_discount": 1,
      "orders_total": 1,
      "shareable_url": "https://example.com",
      "type": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "used": 1,
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `applies_to` | string |  |
| `applies_to_clients` | string |  |
| `code` | string |  |
| `coupon` | string |  |
| `created_at` | date |  |
| `id` | number |  |
| `limit` | number |  |
| `orders_discount` | number |  |
| `orders_total` | number |  |
| `shareable_url` | string |  |
| `type` | string |  |
| `updated_at` | date |  |
| `used` | number |  |
| `value` | number |  |

## Native endpoint

Through the native Shopkit API, this operation is `PUT /coupon` (base URL `https://api.shopk.it/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-coupon.md) for the provider-specific parameters and requirements.

