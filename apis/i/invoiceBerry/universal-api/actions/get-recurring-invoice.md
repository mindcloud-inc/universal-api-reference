# InvoiceBerry: Get Recurring Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-recurring-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InvoiceBerry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-recurring-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/get-recurring-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `apiKey` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "auto_send": "string",
      "client_firstname": "Ava",
      "client_id": "string",
      "client_lastname": "Chen",
      "client_name": "Ava Chen",
      "currency": "string",
      "discount": "string",
      "email_message": "ava@example.com",
      "email_own": "ava@example.com",
      "end_date": "2026-05-07T12:00:00.000Z",
      "frequency": "string",
      "id": "string",
      "items": [
        {}
      ],
      "language": "string",
      "last_invoice_date": "2026-05-07T12:00:00.000Z",
      "notes": "string",
      "payment_terms_days": "string",
      "po_number": "string",
      "profile_number": "string",
      "send_to": {},
      "start_date": "2026-05-07T12:00:00.000Z",
      "terms": "string",
      "total": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auto_send` | string |  |
| `client_firstname` | string |  |
| `client_id` | string |  |
| `client_lastname` | string |  |
| `client_name` | string |  |
| `currency` | string |  |
| `discount` | string |  |
| `email_message` | string |  |
| `email_own` | string |  |
| `end_date` | date |  |
| `frequency` | string |  |
| `id` | string |  |
| `items` | array<object> |  |
| `language` | string |  |
| `last_invoice_date` | date |  |
| `notes` | string |  |
| `payment_terms_days` | string |  |
| `po_number` | string |  |
| `profile_number` | string |  |
| `send_to` | object |  |
| `start_date` | date |  |
| `terms` | string |  |
| `total` | string |  |

## Native endpoint

Through the native InvoiceBerry API, this operation is `POST /api` (base URL `https://www.invoiceberry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-recurring-invoice.md) for the provider-specific parameters and requirements.

