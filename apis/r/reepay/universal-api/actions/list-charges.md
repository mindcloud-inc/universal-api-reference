# Reepay: List Charges

Retrieves charges from Reepay.

```
POST https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-charges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Reepay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-charges/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/reepay/actions/list-charges/run', {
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
      "amount": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "customer": "string",
      "handle": "string",
      "order_lines": [
        {
          "amount": 1,
          "ordertext": "string",
          "quantity": 1,
          "vat": 1
        }
      ],
      "payment_context": {},
      "processing": true,
      "refunded_amount": 1,
      "source": {
        "offline_agreement_handle": "string",
        "offline_payment_instructions": "string",
        "type": "string"
      },
      "state": "string",
      "transaction": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created` | date |  |
| `currency` | string |  |
| `customer` | string |  |
| `handle` | string |  |
| `order_lines[].amount` | number |  |
| `order_lines[].ordertext` | string |  |
| `order_lines[].quantity` | number |  |
| `order_lines[].vat` | number |  |
| `payment_context` | object |  |
| `processing` | boolean |  |
| `refunded_amount` | number |  |
| `source.offline_agreement_handle` | string |  |
| `source.offline_payment_instructions` | string |  |
| `source.type` | string |  |
| `state` | string |  |
| `transaction` | string |  |

## Native endpoint

Through the native Reepay API, this operation is `GET /v1/list/charge` (base URL `https://api.frisbii.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-charges.md) for the provider-specific parameters and requirements.

