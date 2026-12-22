# Stripe: List Checkout Sessions



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-checkout-sessions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-checkout-sessions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-checkout-sessions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `customer` | string | no | Example: `cus_...`. |
| `status` | list | no | One of: `0`, `1`, `2`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentIntent` | string | no | Example: `pi_...`. |
| `subscription` | string | no | Example: `sub_...`. |
| `paymentLink` | string | no | Example: `plink_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountTotal": 1,
      "created": 1,
      "currency": "string",
      "customer": "string",
      "customerDetails": {},
      "expiresAt": 1,
      "id": "string",
      "invoice": "string",
      "metadata": {},
      "mode": "string",
      "paymentIntent": "string",
      "paymentStatus": "string",
      "status": "string",
      "subscription": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountTotal` | number |  |
| `created` | number |  |
| `currency` | string |  |
| `customer` | string |  |
| `customerDetails` | object |  |
| `expiresAt` | number |  |
| `id` | string |  |
| `invoice` | string |  |
| `metadata` | object |  |
| `mode` | string |  |
| `paymentIntent` | string |  |
| `paymentStatus` | string |  |
| `status` | string |  |
| `subscription` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET checkout/sessions` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-checkout-sessions.md) for the provider-specific parameters and requirements.

