# MoneyBird: Create Sales Invoice

Creates a new sales invoice in MoneyBird.

```
POST https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/create-sales-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MoneyBird `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/create-sales-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "administrationId": "string",
    "salesInvoice.contactId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/moneyBird/actions/create-sales-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "administrationId": "string",
      "salesInvoice.contactId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `administrationId` | string | yes | Moneybird administration ID. |
| `salesInvoice` | object | no |  |
| `salesInvoice.contactId` | string | yes |  |
| `salesInvoice.reference` | string | no |  |
| `salesInvoice.currency` | string | no |  |
| `salesInvoice.pricesAreInclTax` | boolean | no |  |
| `salesInvoice.detailsAttributes[]` | array<object> | no |  |
| `salesInvoice.detailsAttributes[].description` | string | no |  |
| `salesInvoice.detailsAttributes[].amount` | number | no |  |
| `salesInvoice.detailsAttributes[].price` | number | no |  |
| `salesInvoice.detailsAttributes[].taxRateId` | string | no |  |
| `salesInvoice.detailsAttributes[].ledgerAccountId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "administrationId": "string",
      "contact": {},
      "contactId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "details": [
        {}
      ],
      "dueDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "invoiceDate": "2026-05-07T12:00:00.000Z",
      "invoiceId": "string",
      "paidAt": "2026-05-07T12:00:00.000Z",
      "payments": [
        {}
      ],
      "reference": "string",
      "sentAt": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "totalPriceExclTax": "string",
      "totalPriceInclTax": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "version": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `administrationId` | string |  |
| `contact` | object |  |
| `contactId` | string |  |
| `createdAt` | date |  |
| `currency` | string |  |
| `details` | array<object> |  |
| `dueDate` | date |  |
| `id` | string |  |
| `invoiceDate` | date |  |
| `invoiceId` | string |  |
| `paidAt` | date |  |
| `payments` | array<object> |  |
| `reference` | string |  |
| `sentAt` | date |  |
| `state` | string |  |
| `totalPriceExclTax` | string |  |
| `totalPriceInclTax` | string |  |
| `updatedAt` | date |  |
| `version` | number |  |

## Native endpoint

Through the native MoneyBird API, this operation is `POST /:administrationId/sales_invoices.json` (base URL `https://moneybird.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-sales-invoice.md) for the provider-specific parameters and requirements.

