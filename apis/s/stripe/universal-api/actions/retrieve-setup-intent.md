# Stripe: Retrieve SetupIntent



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-setup-intent/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-setup-intent/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "setupIntent": "seti_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-setup-intent/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "setupIntent": "seti_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `setupIntent` | string | yes | Stripe SetupIntent ID returned by the completed setup-mode Checkout Session, for example seti_... Example: `seti_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created": 1,
      "customer": "string",
      "description": "string",
      "id": "string",
      "latestAttempt": "string",
      "livemode": true,
      "object": "string",
      "paymentMethod": "string",
      "paymentMethodTypes": [
        "string"
      ],
      "status": "string",
      "usage": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created` | number | Creation timestamp in seconds |
| `customer` | string | Stripe Customer ID associated with the SetupIntent |
| `description` | string | SetupIntent description |
| `id` | string | Stripe SetupIntent ID |
| `latestAttempt` | string | Latest SetupAttempt ID when available |
| `livemode` | boolean | Whether the SetupIntent exists in live mode |
| `object` | string | Stripe object type |
| `paymentMethod` | string | PaymentMethod ID created or selected by the completed SetupIntent |
| `paymentMethodTypes` | array<string> | Payment method types allowed for the SetupIntent |
| `status` | string | SetupIntent status |
| `usage` | string | Expected future usage, such as off_session |

## Native endpoint

Through the native Stripe API, this operation is `GET setup_intents/:setupIntent` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-setup-intent.md) for the provider-specific parameters and requirements.

