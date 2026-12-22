# Stripe: Retrieve Price



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-price/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-price/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "price": "price_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-price/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "price": "price_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `price` | string | yes | Example: `price_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "billingScheme": "string",
      "created": 1,
      "currency": "string",
      "id": "string",
      "lookupKey": "string",
      "nickname": "Ava Chen",
      "product": "string",
      "recurring": {},
      "type": "string",
      "unitAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `billingScheme` | string |  |
| `created` | number |  |
| `currency` | string |  |
| `id` | string |  |
| `lookupKey` | string |  |
| `nickname` | string |  |
| `product` | string |  |
| `recurring` | object |  |
| `type` | string |  |
| `unitAmount` | number |  |

## Native endpoint

Through the native Stripe API, this operation is `GET prices/:price` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-price.md) for the provider-specific parameters and requirements.

