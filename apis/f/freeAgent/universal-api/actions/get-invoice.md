# FreeAgent: Get Invoice

Retrieves detailed invoice information from FreeAgent.

```
POST https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a FreeAgent `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freeAgent/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | FreeAgent invoice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "always_show_bic_and_iban": true,
      "bank_account": "string",
      "comments": "string",
      "contact": "string",
      "contact_name": "Ava Chen",
      "created_at": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dated_on": "2026-05-07T12:00:00.000Z",
      "due_on": "2026-05-07T12:00:00.000Z",
      "due_value": "string",
      "exchange_rate": "string",
      "involves_sales_tax": true,
      "long_status": "string",
      "net_value": "string",
      "omit_header": true,
      "paid_value": "string",
      "payment_terms_in_days": 1,
      "project": "string",
      "reference": "string",
      "send_new_invoice_emails": true,
      "send_reminder_emails": true,
      "send_thank_you_emails": true,
      "show_project_name": true,
      "status": "string",
      "total_value": "string",
      "updated_at": "2026-05-07T12:00:00.000Z",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `always_show_bic_and_iban` | boolean |  |
| `bank_account` | string |  |
| `comments` | string |  |
| `contact` | string |  |
| `contact_name` | string |  |
| `created_at` | date |  |
| `currency` | string |  |
| `dated_on` | date |  |
| `due_on` | date |  |
| `due_value` | string |  |
| `exchange_rate` | string |  |
| `involves_sales_tax` | boolean |  |
| `long_status` | string |  |
| `net_value` | string |  |
| `omit_header` | boolean |  |
| `paid_value` | string |  |
| `payment_terms_in_days` | number |  |
| `project` | string |  |
| `reference` | string |  |
| `send_new_invoice_emails` | boolean |  |
| `send_reminder_emails` | boolean |  |
| `send_thank_you_emails` | boolean |  |
| `show_project_name` | boolean |  |
| `status` | string |  |
| `total_value` | string |  |
| `updated_at` | date |  |
| `url` | string |  |

## Native endpoint

Through the native FreeAgent API, this operation is `GET /invoices/:id` (base URL `https://api.freeagent.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

