# Stripe: List Charges



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-charges/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-charges/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-charges/run', {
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
| `paymentIntent` | string | no | Example: `pi_...`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `created` | object | no | Only return records created during this date interval. |
| `created.gt` | date | no | After this date, exclusive. |
| `created.gte` | date | no | On or after this date, inclusive. |
| `created.lt` | date | no | Before this date, exclusive. |
| `created.lte` | date | no | On or before this date, inclusive. |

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

Through the native Stripe API, this operation is `GET charges` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-charges.md) for the provider-specific parameters and requirements.

