# Stripe: List Customer Payment Methods



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-customer-payment-methods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-customer-payment-methods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customer": "cus_..."
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-customer-payment-methods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customer": "cus_..."
    },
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
| `customer` | string | yes | Example: `cus_...`. |
| `type` | string | no | Example: `card`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `allowRedisplay` | list | no | One of: `0`, `1`, `2`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowRedisplay": "string",
      "billingDetails": {},
      "card": {},
      "created": 1,
      "customer": "string",
      "id": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowRedisplay` | string |  |
| `billingDetails` | object |  |
| `card` | object |  |
| `created` | number |  |
| `customer` | string |  |
| `id` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET customers/:customer/payment_methods` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-customer-payment-methods.md) for the provider-specific parameters and requirements.

