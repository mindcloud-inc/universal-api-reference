# Stripe: Search Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/stripe/actions/search-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stripe `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stripe/actions/search-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "status:'\''paid'\''"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stripe/actions/search-invoices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "status:'paid'"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Example: `status:'paid'`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountDue": 1,
      "amountPaid": 1,
      "amountRemaining": 1,
      "billingReason": "string",
      "collectionMethod": "string",
      "created": 1,
      "currency": "string",
      "customer": "string",
      "dueDate": 1,
      "hostedInvoiceUrl": "https://example.com",
      "id": "string",
      "invoicePdf": "string",
      "lines": {},
      "status": "string",
      "subscription": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number |  |
| `amountPaid` | number |  |
| `amountRemaining` | number |  |
| `billingReason` | string |  |
| `collectionMethod` | string |  |
| `created` | number |  |
| `currency` | string |  |
| `customer` | string |  |
| `dueDate` | number |  |
| `hostedInvoiceUrl` | string |  |
| `id` | string |  |
| `invoicePdf` | string |  |
| `lines` | object |  |
| `status` | string |  |
| `subscription` | string |  |
| `total` | number |  |

## Native endpoint

Through the native Stripe API, this operation is `GET invoices/search` (base URL `https://api.stripe.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-invoices.md) for the provider-specific parameters and requirements.

