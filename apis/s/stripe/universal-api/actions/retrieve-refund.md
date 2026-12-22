# Stripe: Retrieve Refund



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-refund/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-refund/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "refund": "re_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-refund/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "refund": "re_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `refund` | string | yes | Example: `re_...`. |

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
      "id": "string",
      "paymentIntent": "string",
      "reason": "string",
      "receiptNumber": "string",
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
| `id` | string |  |
| `paymentIntent` | string |  |
| `reason` | string |  |
| `receiptNumber` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET refunds/:refund` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-refund.md) for the provider-specific parameters and requirements.

