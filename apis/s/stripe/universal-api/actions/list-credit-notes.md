# Stripe: List Credit Notes



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-credit-notes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-credit-notes/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-credit-notes/run', {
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
| `invoice` | string | no | Example: `in_...`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "created": 1,
      "currency": "string",
      "customer": "string",
      "id": "string",
      "invoice": "string",
      "lines": {},
      "number": "string",
      "pdf": "string",
      "reason": "string",
      "status": "string",
      "total": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `created` | number |  |
| `currency` | string |  |
| `customer` | string |  |
| `id` | string |  |
| `invoice` | string |  |
| `lines` | object |  |
| `number` | string |  |
| `pdf` | string |  |
| `reason` | string |  |
| `status` | string |  |
| `total` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Stripe API, this operation is `GET credit_notes` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-credit-notes.md) for the provider-specific parameters and requirements.

