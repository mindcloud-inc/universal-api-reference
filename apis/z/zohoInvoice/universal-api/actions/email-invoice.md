# Zoho Invoice: Email Invoice

Emails an invoice from Zoho Invoice.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/email-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Invoice `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/email-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organizationId": "string",
    "invoiceId": "string",
    "toMailIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInvoice/actions/email-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organizationId": "string",
      "invoiceId": "string",
      "toMailIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organizationId` | list<string> | yes | ID of the organization header X-com-zoho-invoice-organizationid. |
| `invoiceId` | string | yes | Unique identifier of the invoice. |
| `sendFromOrgEmailId` | boolean | no | Boolean to trigger the email from the organization's email address. |
| `toMailIds[]` | array<string> | yes | Array of email addresses of the recipients. |
| `ccMailIds[]` | array<string> | no | Array of email addresses of the recipients to be CC'd. |
| `subject` | string | no | The subject of the mail. |
| `body` | string | no | The body content of the mail. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sendCustomerStatement` | boolean | no | Send customer statement PDF with the email. |
| `sendAttachment` | boolean | no | Send the invoice attachment with the email. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "isFirstEmail": true,
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number |  |
| `isFirstEmail` | boolean |  |
| `message` | string |  |

## Native endpoint

Through the native Zoho Invoice API, this operation is `POST /invoices/:invoice_id/email` (base URL `https://www.zohoapis.com/invoice/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/email-invoice.md) for the provider-specific parameters and requirements.

