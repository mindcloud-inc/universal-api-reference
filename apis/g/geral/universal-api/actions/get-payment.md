# Geral: Get Payment

Retrieves an account payment from Geral by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-payment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geral `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-payment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geral/actions/get-payment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentId` | number | yes | The payment ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "currency": "string",
      "datetime": "2026-05-07T12:00:00.000Z",
      "email": "ava@example.com",
      "frequency": "string",
      "id": 1,
      "name": "Ava Chen",
      "plan_id": 1,
      "processor": "string",
      "status": true,
      "total_amount": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency` | string | Payment currency. |
| `datetime` | date | Creation timestamp. |
| `email` | string | Billing email. |
| `frequency` | string | Billing frequency. |
| `id` | number | Payment ID. |
| `name` | string | Billing name. |
| `plan_id` | number | Plan ID. |
| `processor` | string | Payment processor. |
| `status` | boolean | Payment status. |
| `total_amount` | string | Total payment amount. |
| `type` | string | Payment type. |

## Native endpoint

Through the native Geral API, this operation is `GET /payments/:payment_id` (base URL `https://ger.al/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-payment.md) for the provider-specific parameters and requirements.

