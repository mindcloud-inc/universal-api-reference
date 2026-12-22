# Beds24: List Stripe Payment Methods

Retrieves Stripe payment methods for a booking from Beds24.

```
POST https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-stripe-payment-methods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Beds24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-stripe-payment-methods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookingId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/beds24/actions/list-stripe-payment-methods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookingId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookingId` | number | yes | Beds24 booking ID whose Stripe payment methods should be listed. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "stripePaymentMethod": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `stripePaymentMethod` | object |  |

## Native endpoint

Through the native Beds24 API, this operation is `GET /channels/stripe/paymentMethods` (base URL `https://beds24.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stripe-payment-methods.md) for the provider-specific parameters and requirements.

