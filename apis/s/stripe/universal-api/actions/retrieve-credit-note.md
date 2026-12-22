# Stripe: Retrieve Credit Note



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-credit-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-credit-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "creditNote": "cn_..."
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/retrieve-credit-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "creditNote": "cn_..."
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `creditNote` | string | yes | Example: `cn_...`. |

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

Through the native Stripe API, this operation is `GET credit_notes/:creditNote` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-credit-note.md) for the provider-specific parameters and requirements.

