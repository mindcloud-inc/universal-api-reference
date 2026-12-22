# Paystack: Fetch Payment Request



```
POST https://connect.mindcloud.co/v2/universal/apps/paystack/actions/fetch-payment-request/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paystack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paystack/actions/fetch-payment-request/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentRequestIdOrCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paystack/actions/fetch-payment-request/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentRequestIdOrCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentRequestIdOrCode` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "createdAt": "string",
      "currency": "string",
      "customer": {},
      "description": "string",
      "due_date": "string",
      "id": 1,
      "invoice_number": 1,
      "offline_reference": "string",
      "paid": true,
      "request_code": "string",
      "status": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `customer` | object |  |
| `description` | string |  |
| `due_date` | string |  |
| `id` | number |  |
| `invoice_number` | number |  |
| `offline_reference` | string |  |
| `paid` | boolean |  |
| `request_code` | string |  |
| `status` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Paystack API, this operation is `GET /paymentrequest/:paymentRequestIdOrCode` (base URL `https://api.paystack.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-payment-request.md) for the provider-specific parameters and requirements.

