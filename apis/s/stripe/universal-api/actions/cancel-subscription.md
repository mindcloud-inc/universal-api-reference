# Stripe: Cancel Subscription

Cancels an existing subscription in Stripe.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/cancel-subscription/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/cancel-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subscriptionExposedId": "sub_1MowQVLkdIwHu7ixeRlqHVzs"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/cancel-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subscriptionExposedId": "sub_1MowQVLkdIwHu7ixeRlqHVzs"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subscriptionExposedId` | string | yes | Subscription identifier. Example: `sub_1MowQVLkdIwHu7ixeRlqHVzs`. |
| `invoiceNow` | boolean | no | Generate a final invoice now. Example: `false`. |
| `prorate` | boolean | no | Apply prorations on cancellation. Example: `true`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cancellationComment` | string | no | Optional free-text cancellation comment. |
| `cancellationFeedback` | list<string> | no | Structured cancellation feedback enum. One of: `customer_service`, `low_quality`, `missing_features`, `other`, `switched_service`, `too_complex`, `too_expensive`, `unused`. |
| `expand` | list<string> | no | Fields to expand in the response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cancelAt": 1,
      "cancelAtPeriodEnd": true,
      "currentPeriodEnd": 1,
      "currentPeriodStart": 1,
      "customer": "string",
      "defaultPaymentMethod": "string",
      "id": "string",
      "items": {},
      "latestInvoice": "string",
      "metadata": {},
      "object": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cancelAt` | number |  |
| `cancelAtPeriodEnd` | boolean |  |
| `currentPeriodEnd` | number |  |
| `currentPeriodStart` | number |  |
| `customer` | string |  |
| `defaultPaymentMethod` | string |  |
| `id` | string |  |
| `items` | object |  |
| `latestInvoice` | string |  |
| `metadata` | object |  |
| `object` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `DELETE subscriptions/:subscription_exposed_id` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-subscription.md) for the provider-specific parameters and requirements.

