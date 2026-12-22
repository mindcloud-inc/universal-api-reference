# Visma eAccounting: Convert Customer Invoice Draft To Customer Invoice

Creates a customer invoice from a draft in Visma eAccounting.

```
POST https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/convert-customer-invoice-draft-to-customer-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Visma eAccounting `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/convert-customer-invoice-draft-to-customer-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vismaEAccounting/actions/convert-customer-invoice-draft-to-customer-invoice/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "currencyCode": "string",
      "customerId": "string",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "invoiceDate": "2026-05-07T12:00:00.000Z",
      "invoiceNumber": "string",
      "isCreditInvoice": true,
      "rows": [
        [
          {}
        ]
      ],
      "totalAmount": 1,
      "totalVatAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currencyCode` | string |  |
| `customerId` | string |  |
| `dueDate` | date |  |
| `id` | string |  |
| `invoiceDate` | date |  |
| `invoiceNumber` | string |  |
| `isCreditInvoice` | boolean |  |
| `rows[]` | array<object> |  |
| `rows[].id` | string |  |
| `rows[].quantity` | number |  |
| `rows[].text` | string |  |
| `rows[].unitPrice` | number |  |
| `totalAmount` | number |  |
| `totalVatAmount` | number |  |

## Native endpoint

Through the native Visma eAccounting API, this operation is `POST /customerinvoicedrafts/{customerInvoiceDraftId}/convert` (base URL `https://eaccountingapi.vismaonline.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-customer-invoice-draft-to-customer-invoice.md) for the provider-specific parameters and requirements.

