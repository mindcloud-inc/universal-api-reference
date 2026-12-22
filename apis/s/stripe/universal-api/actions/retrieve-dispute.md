# Stripe: Retrieve Dispute



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-dispute/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-dispute/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "dispute": "dp_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-dispute/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "dispute": "dp_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `dispute` | string | yes | Example: `dp_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "charge": "string",
      "created": 1,
      "currency": "string",
      "evidenceDetails": {},
      "id": "string",
      "isChargeRefundable": true,
      "paymentIntent": "string",
      "reason": "string",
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
| `charge` | string |  |
| `created` | number |  |
| `currency` | string |  |
| `evidenceDetails` | object |  |
| `id` | string |  |
| `isChargeRefundable` | boolean |  |
| `paymentIntent` | string |  |
| `reason` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET disputes/:dispute` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-dispute.md) for the provider-specific parameters and requirements.

