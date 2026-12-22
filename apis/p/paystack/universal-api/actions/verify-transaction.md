# Paystack: Verify Transaction



```
POST https://connect.mindcloud.co/v2/universal/apps/paystack/actions/verify-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paystack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paystack/actions/verify-transaction/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "reference": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paystack/actions/verify-transaction/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "reference": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `reference` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "authorization": {},
      "channel": "string",
      "created_at": "string",
      "currency": "string",
      "customer": {},
      "gateway_response": "string",
      "id": 1,
      "paid_at": "string",
      "reference": "string",
      "requested_amount": 1,
      "status": "string",
      "transaction_date": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `authorization` | object |  |
| `channel` | string |  |
| `created_at` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `gateway_response` | string |  |
| `id` | number |  |
| `paid_at` | string |  |
| `reference` | string |  |
| `requested_amount` | number |  |
| `status` | string |  |
| `transaction_date` | string |  |

## Native endpoint

Through the native Paystack API, this operation is `GET /transaction/verify/:reference` (base URL `https://api.paystack.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/verify-transaction.md) for the provider-specific parameters and requirements.

