# Makeplans: List Orders

Retrieves orders from Makeplans.

```
POST https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Makeplans `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/makeplans/actions/list-orders/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `state` | string | no | Filter by order state: pending, confirmed, or cancelled. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": 1,
      "coupon_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "discount_amount": 1,
      "id": 1,
      "order_line_items": [
        {}
      ],
      "paid_amount": 1,
      "payable_amount": 1,
      "person": {},
      "person_id": 1,
      "settled_at": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "total": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | number |  |
| `coupon_id` | number |  |
| `created_at` | date |  |
| `discount_amount` | number |  |
| `id` | number |  |
| `order_line_items` | array<object> |  |
| `paid_amount` | number |  |
| `payable_amount` | number |  |
| `person` | object |  |
| `person_id` | number |  |
| `settled_at` | date |  |
| `state` | string |  |
| `total` | number |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Makeplans API, this operation is `GET /orders` (base URL `https://{{credentials.accountDomain}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-orders.md) for the provider-specific parameters and requirements.

