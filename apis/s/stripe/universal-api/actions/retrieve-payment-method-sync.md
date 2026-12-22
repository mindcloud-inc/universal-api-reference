# Stripe: Retrieve Payment Method sync



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-payment-method-sync/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-payment-method-sync/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentMethodId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-payment-method-sync/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentMethodId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `paymentMethodId` | string | yes | Stripe PaymentMethod ID to retrieve (for example, pm_...). |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billingDetails": {
        "email": "ava@example.com",
        "name": "Ava Chen"
      },
      "card": {
        "brand": "string",
        "country": "string",
        "funding": "string",
        "last4": "string",
        "networks": {
          "available": [
            "string"
          ]
        },
        "wallet": {
          "type": "string"
        }
      },
      "created": 1,
      "customer": "string",
      "id": "string",
      "livemode": true,
      "object": "string",
      "type": "string",
      "usBankAccount": {
        "accountType": "string",
        "bankName": "Ava Chen",
        "last4": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billingDetails.email` | string |  |
| `billingDetails.name` | string |  |
| `card.brand` | string |  |
| `card.country` | string |  |
| `card.funding` | string |  |
| `card.last4` | string |  |
| `card.networks.available[]` | string |  |
| `card.wallet.type` | string |  |
| `created` | number |  |
| `customer` | string |  |
| `id` | string |  |
| `livemode` | boolean |  |
| `object` | string |  |
| `type` | string |  |
| `usBankAccount.accountType` | string |  |
| `usBankAccount.bankName` | string |  |
| `usBankAccount.last4` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET payment_methods/:paymentMethodId` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-payment-method-sync.md) for the provider-specific parameters and requirements.

