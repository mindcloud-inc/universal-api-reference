# Stripe: Retrieve Charge



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-charge/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-charge/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "charge": "ch_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-charge/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "charge": "ch_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `charge` | string | yes | Example: `ch_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "amountCaptured": 1,
      "amountRefunded": 1,
      "created": 1,
      "currency": "string",
      "customer": "string",
      "description": "string",
      "disputed": true,
      "id": "string",
      "outcome": {},
      "paid": true,
      "paymentIntent": "string",
      "paymentMethod": "string",
      "receiptUrl": "https://example.com",
      "refunded": true,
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
| `amountCaptured` | number |  |
| `amountRefunded` | number |  |
| `created` | number |  |
| `currency` | string |  |
| `customer` | string |  |
| `description` | string |  |
| `disputed` | boolean |  |
| `id` | string |  |
| `outcome` | object |  |
| `paid` | boolean |  |
| `paymentIntent` | string |  |
| `paymentMethod` | string |  |
| `receiptUrl` | string |  |
| `refunded` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET charges/:charge` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-charge.md) for the provider-specific parameters and requirements.

