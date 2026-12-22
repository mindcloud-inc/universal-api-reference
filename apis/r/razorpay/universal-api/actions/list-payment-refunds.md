# Razorpay: List Payment Refunds

Retrieves refunds for a specific payment from Razorpay.

```
POST https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-payment-refunds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Razorpay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-payment-refunds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/list-payment-refunds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Unique identifier of the payment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acquirerData": {},
      "amount": 1,
      "batchId": "string",
      "createdAt": 1,
      "currency": "string",
      "entity": "string",
      "id": "string",
      "notes": {},
      "paymentId": "string",
      "receipt": "string",
      "speedProcessed": "string",
      "speedRequested": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `acquirerData` | object |  |
| `amount` | number |  |
| `batchId` | string |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `entity` | string |  |
| `id` | string |  |
| `notes` | object |  |
| `paymentId` | string |  |
| `receipt` | string |  |
| `speedProcessed` | string |  |
| `speedRequested` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Razorpay API, this operation is `GET /v1/payments/:id/refunds` (base URL `https://api.razorpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-payment-refunds.md) for the provider-specific parameters and requirements.

