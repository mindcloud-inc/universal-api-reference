# ChargeDesk: List Products

Retrieves products from ChargeDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-products/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeDesk `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-products/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeDesk/actions/list-products/run', {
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
      "amount": "string",
      "amount_formatted": "string",
      "chargeable": "string",
      "company": "string",
      "currency": "string",
      "description": "string",
      "first_seen": 1,
      "interval": "string",
      "interval_count": "string",
      "name": "Ava Chen",
      "object": "string",
      "product_id": "string",
      "quantity": "string",
      "status": "string",
      "support_url": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | string |  |
| `amount_formatted` | string |  |
| `chargeable` | string |  |
| `company` | string |  |
| `currency` | string |  |
| `description` | string |  |
| `first_seen` | number |  |
| `interval` | string |  |
| `interval_count` | string |  |
| `name` | string |  |
| `object` | string |  |
| `product_id` | string |  |
| `quantity` | string |  |
| `status` | string |  |
| `support_url` | string |  |
| `url` | string |  |

## Native endpoint

Through the native ChargeDesk API, this operation is `GET /products` (base URL `https://api.chargedesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-products.md) for the provider-specific parameters and requirements.

