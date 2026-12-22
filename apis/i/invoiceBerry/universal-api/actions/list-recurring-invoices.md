# InvoiceBerry: List Recurring Invoices



```
POST https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/list-recurring-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a InvoiceBerry `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/list-recurring-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/invoiceBerry/actions/list-recurring-invoices/run', {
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
      "client_name": "Ava Chen",
      "currency": "string",
      "end_date": "string",
      "frequency": "string",
      "id": "string",
      "last_invoice_date": "2026-05-07T12:00:00.000Z",
      "profile_number": "string",
      "start_date": "string",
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
| `client_name` | string |  |
| `currency` | string |  |
| `end_date` | string |  |
| `frequency` | string |  |
| `id` | string |  |
| `last_invoice_date` | date |  |
| `profile_number` | string |  |
| `start_date` | string |  |
| `total` | string |  |

## Native endpoint

Through the native InvoiceBerry API, this operation is `POST /api` (base URL `https://www.invoiceberry.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-recurring-invoices.md) for the provider-specific parameters and requirements.

