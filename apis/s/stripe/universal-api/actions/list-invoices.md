# Stripe: List Invoices

Retrieves invoices from your Stripe account.

```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-invoices/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/list-invoices/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "amountDue": 1,
      "amountPaid": 1,
      "created": 1,
      "currency": "string",
      "customer": "string",
      "hostedInvoiceUrl": "https://example.com",
      "id": "string",
      "object": "string",
      "status": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number | Amount due |
| `amountPaid` | number | Amount paid |
| `created` | number | Creation timestamp in seconds |
| `currency` | string | Invoice currency |
| `customer` | string | Customer ID |
| `hostedInvoiceUrl` | string | Hosted invoice URL |
| `id` | string | Invoice ID |
| `object` | string | Stripe object type |
| `status` | string | Invoice status |
| `total` | number | Invoice total |

## Native endpoint

Through the native Stripe API, this operation is `GET invoices` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-invoices.md) for the provider-specific parameters and requirements.

