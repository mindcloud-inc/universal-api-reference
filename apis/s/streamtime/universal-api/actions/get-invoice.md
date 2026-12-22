# Streamtime: Get Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Streamtime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceId": "1601169"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/streamtime/actions/get-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceId": "1601169"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | number | yes | Invoice ID. Example: `1601169`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdDatetime": "2026-05-07T12:00:00.000Z",
      "createdUserId": 1,
      "currencyCode": "string",
      "discount": 1,
      "dueDate": "string",
      "exchangeRate": 1,
      "externalAccountingPlatformId": 1,
      "externalInvoiceId": "string",
      "id": 1,
      "instalment": 1,
      "invoiceCurrencyAmountPaidIncTax": 1,
      "invoiceCurrencyBalance": 1,
      "invoiceCurrencyTotalAmountExTax": 1,
      "invoiceCurrencyTotalAmountIncTax": 1,
      "invoiceCurrencyTotalAmountTax": 1,
      "invoiceDate": "string",
      "invoiceStatus": {},
      "invoiceType": {},
      "jobId": 1,
      "name": "Ava Chen",
      "number": "string",
      "paidDate": "string",
      "reference": "string",
      "sentByUserId": 1,
      "sentDate": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdDatetime` | date | Created timestamp |
| `createdUserId` | number | Creator user ID |
| `currencyCode` | string | Currency code |
| `discount` | number | Discount percentage |
| `dueDate` | string | Due date |
| `exchangeRate` | number | Exchange rate |
| `externalAccountingPlatformId` | number | External accounting platform ID |
| `externalInvoiceId` | string | External invoice ID |
| `id` | number | Invoice ID |
| `instalment` | number | Instalment percentage |
| `invoiceCurrencyAmountPaidIncTax` | number | Paid amount including tax |
| `invoiceCurrencyBalance` | number | Outstanding balance |
| `invoiceCurrencyTotalAmountExTax` | number | Total amount excluding tax |
| `invoiceCurrencyTotalAmountIncTax` | number | Total amount including tax |
| `invoiceCurrencyTotalAmountTax` | number | Tax amount |
| `invoiceDate` | string | Invoice date |
| `invoiceStatus` | object | Invoice status |
| `invoiceType` | object | Invoice type |
| `jobId` | number | Job ID |
| `name` | string | Invoice name |
| `number` | string | Invoice number |
| `paidDate` | string | Paid date |
| `reference` | string | Invoice reference |
| `sentByUserId` | number | Sender user ID |
| `sentDate` | string | Invoice sent date |

## Native endpoint

Through the native Streamtime API, this operation is `GET /invoices/:invoice_id` (base URL `https://api.streamtime.net/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

