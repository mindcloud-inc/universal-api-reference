# Razorpay: Capture Payment

Captures an authorized payment in Razorpay.

```
POST https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/capture-payment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Razorpay `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/capture-payment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "amount": 1,
    "currency": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/razorpay/actions/capture-payment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "amount": 1,
      "currency": "string"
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
| `amount` | number | yes | Amount to capture in the smallest currency subunit. |
| `currency` | string | yes | ISO currency code for capture (for example INR). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "acquirerData": {},
      "amount": 1,
      "amountRefunded": 1,
      "captured": true,
      "cardId": "string",
      "contact": "string",
      "createdAt": 1,
      "currency": "string",
      "description": "string",
      "email": "ava@example.com",
      "entity": "string",
      "errorCode": "string",
      "errorDescription": "string",
      "errorReason": "string",
      "errorSource": "string",
      "errorStep": "string",
      "fee": 1,
      "id": "string",
      "international": true,
      "method": "string",
      "notes": {},
      "orderId": "string",
      "refundStatus": "string",
      "status": "string",
      "tax": 1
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
| `amountRefunded` | number |  |
| `captured` | boolean |  |
| `cardId` | string |  |
| `contact` | string |  |
| `createdAt` | number |  |
| `currency` | string |  |
| `description` | string |  |
| `email` | string |  |
| `entity` | string |  |
| `errorCode` | string |  |
| `errorDescription` | string |  |
| `errorReason` | string |  |
| `errorSource` | string |  |
| `errorStep` | string |  |
| `fee` | number |  |
| `id` | string |  |
| `international` | boolean |  |
| `method` | string |  |
| `notes` | object |  |
| `orderId` | string |  |
| `refundStatus` | string |  |
| `status` | string |  |
| `tax` | number |  |

## Native endpoint

Through the native Razorpay API, this operation is `POST /v1/payments/:id/capture` (base URL `https://api.razorpay.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-payment.md) for the provider-specific parameters and requirements.

