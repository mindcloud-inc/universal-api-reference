# Stripe: Create Variable-Amount Checkout Session

Creates a new checkout session in Stripe.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/create-checkout-session-copy/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/create-checkout-session-copy/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "mode": "payment",
    "priceDataCurrency": "string",
    "unitAmount": 1,
    "productName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/create-checkout-session-copy/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "mode": "payment",
      "priceDataCurrency": "string",
      "unitAmount": 1,
      "productName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `mode` | list<string> | yes | Checkout mode: payment, setup, or subscription. One of: `payment`, `setup`, `subscription`. Example: `payment`. |
| `lineItems[]` | array<object> | no | Line items for this checkout session. |
| `lineItems[].quantity` | number | no | Quantity for the line item. Example: `1`. |
| `successUrl` | string | no | URL to redirect customers after successful checkout in hosted mode. Example: `https://example.com/success`. |
| `cancelUrl` | string | no | URL to redirect customers if they cancel checkout. Example: `https://example.com/cancel`. |
| `customer` | string | no | Existing customer ID to prefill checkout. Example: `cus_123`. |
| `priceDataCurrency` | string | yes | Three-letter lowercase currency code for the inline Stripe Price, for example usd. |
| `unitAmount` | number | yes | Positive integer amount in the currency's smallest unit (cents for USD). |
| `productName` | string | yes | Customer-visible product or payment-request name. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `returnUrl` | string | no | URL to return customers to your site for embedded/custom UI modes. Example: `https://example.com/return`. |
| `customerEmail` | string | no | Email used to prefill customer data when no customer ID is provided. Example: `customer@example.com`. |
| `paymentMethodTypes[]` | array<string> | no | Allowed payment method types for this session. Example: `["card"]`. |
| `uiMode` | list<string> | no | Checkout UI mode: hosted, embedded, or custom. One of: `custom`, `embedded`, `hosted`. Example: `hosted`. |
| `clientReferenceId` | string | no | Reference ID to reconcile session with your internal systems. Example: `order_123`. |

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
      "id": "string",
      "mode": "string",
      "object": "string",
      "paymentStatus": "string",
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountTotal` | number | Total amount |
| `created` | number | Creation timestamp in seconds |
| `currency` | string | Session currency |
| `customer` | string | Customer ID |
| `id` | string | Checkout session ID |
| `mode` | string | Checkout mode |
| `object` | string | Stripe object type |
| `paymentStatus` | string | Payment status |
| `status` | string | Session status |
| `url` | string | Hosted checkout URL |

## Native endpoint

Through the native Stripe API, this operation is `POST checkout/sessions` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-checkout-session-copy.md) for the provider-specific parameters and requirements.

