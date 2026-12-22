# Stripe: Capture Payment Intent

Captures an existing payment intent in Stripe.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/capture-payment-intent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/capture-payment-intent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "intent": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/capture-payment-intent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "intent": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `intent` | string | yes | PaymentIntent ID to capture. |
| `amountToCapture` | number | no | Amount to capture from the PaymentIntent. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `finalCapture` | boolean | no | Set to false when performing incremental captures. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "amountCapturable": 1,
      "amountReceived": 1,
      "canceledAt": 1,
      "cancellationReason": "string",
      "captureMethod": "string",
      "clientSecret": "string",
      "created": 1,
      "currency": "string",
      "description": "string",
      "id": "string",
      "latestCharge": "string",
      "object": "string",
      "paymentMethod": "string",
      "paymentMethodTypes": [
        "string"
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `amountCapturable` | number |  |
| `amountReceived` | number |  |
| `canceledAt` | number |  |
| `cancellationReason` | string |  |
| `captureMethod` | string |  |
| `clientSecret` | string |  |
| `created` | number |  |
| `currency` | string |  |
| `description` | string |  |
| `id` | string |  |
| `latestCharge` | string |  |
| `object` | string |  |
| `paymentMethod` | string |  |
| `paymentMethodTypes` | array<string> |  |
| `status` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `POST payment_intents/:intent/capture` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/capture-payment-intent.md) for the provider-specific parameters and requirements.

