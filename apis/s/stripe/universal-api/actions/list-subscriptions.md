# Stripe: List Subscriptions



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscriptions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscriptions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-subscriptions/run', {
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
| `customer` | string | no | Only return subscriptions for this Stripe customer ID. Example: `cus_...`. |
| `status` | list<string> | no | Only return subscriptions with the selected Stripe subscription status. One of: `active`, `all`, `canceled`, `ended`, `incomplete`, `incomplete_expired`, `past_due`, `paused`, `trialing`, `unpaid`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `collectionMethod` | list<string> | no | Only return subscriptions collected automatically or paid by sent invoice. One of: `charge_automatically`, `send_invoice`. |
| `price` | string | no | Only return subscriptions containing this recurring Stripe price ID. Example: `price_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelAt": 1,
      "cancelAtPeriodEnd": true,
      "canceledAt": 1,
      "collectionMethod": "string",
      "created": 1,
      "currency": "string",
      "currentPeriodEnd": 1,
      "currentPeriodStart": 1,
      "customer": "string",
      "endedAt": 1,
      "id": "string",
      "items": {},
      "latestInvoice": "string",
      "metadata": {},
      "plan": {},
      "quantity": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelAt` | number | Scheduled cancellation timestamp in seconds |
| `cancelAtPeriodEnd` | boolean | Whether the subscription is scheduled to cancel at the end of the current period |
| `canceledAt` | number | Cancellation request timestamp in seconds |
| `collectionMethod` | string | How recurring invoices are collected |
| `created` | number | Subscription creation timestamp in seconds |
| `currency` | string | Three-letter subscription currency code |
| `currentPeriodEnd` | number | Current billing period end timestamp in seconds |
| `currentPeriodStart` | number | Current billing period start timestamp in seconds |
| `customer` | string | Stripe customer ID that owns the subscription |
| `endedAt` | number | Timestamp when the subscription ended |
| `id` | string | Subscription ID |
| `items` | object | Subscription items and their recurring prices |
| `latestInvoice` | string | Most recent invoice ID |
| `metadata` | object | Custom subscription metadata |
| `plan` | object | Primary recurring plan details when present |
| `quantity` | number | Subscription quantity when present |
| `status` | string | Current subscription status |

## Native endpoint

Through the native Stripe API, this operation is `GET subscriptions` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-subscriptions.md) for the provider-specific parameters and requirements.

