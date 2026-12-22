# Ascora: Get Supplier Invoice

Retrieves a supplier invoice from Ascora.

```
POST https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-supplier-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ascora `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-supplier-invoice/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/get-supplier-invoice/run', {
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
| `id` | string | yes | Supplier Invoice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "success": true,
      "supplierInvoice": {
        "accepted": true,
        "accountCode": "string",
        "createdOn": "2026-05-07T12:00:00.000Z",
        "dueDate": "2026-05-07T12:00:00.000Z",
        "invoiceDate": "2026-05-07T12:00:00.000Z",
        "isExpense": true,
        "lines": [
          {
            "accountCode": "string",
            "description": "string",
            "isTaxable": true,
            "partNumber": "string",
            "quantity": 1,
            "reference": "string",
            "totalAmountExTax": 1,
            "totalAmountIncTax": 1,
            "unitCostExTax": 1
          }
        ],
        "sentToAccounts": true,
        "supplier": {
          "id": "string",
          "name": "Ava Chen"
        },
        "supplierInvoiceId": "string",
        "totalAmountExTax": 1,
        "totalAmountIncTax": 1,
        "trackingNumber": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `success` | boolean |  |
| `supplierInvoice.accepted` | boolean |  |
| `supplierInvoice.accountCode` | string |  |
| `supplierInvoice.createdOn` | date |  |
| `supplierInvoice.dueDate` | date |  |
| `supplierInvoice.invoiceDate` | date |  |
| `supplierInvoice.isExpense` | boolean |  |
| `supplierInvoice.lines[].accountCode` | string |  |
| `supplierInvoice.lines[].description` | string |  |
| `supplierInvoice.lines[].isTaxable` | boolean |  |
| `supplierInvoice.lines[].partNumber` | string |  |
| `supplierInvoice.lines[].quantity` | number |  |
| `supplierInvoice.lines[].reference` | string |  |
| `supplierInvoice.lines[].totalAmountExTax` | number |  |
| `supplierInvoice.lines[].totalAmountIncTax` | number |  |
| `supplierInvoice.lines[].unitCostExTax` | number |  |
| `supplierInvoice.sentToAccounts` | boolean |  |
| `supplierInvoice.supplier.id` | string |  |
| `supplierInvoice.supplier.name` | string |  |
| `supplierInvoice.supplierInvoiceId` | string |  |
| `supplierInvoice.totalAmountExTax` | number |  |
| `supplierInvoice.totalAmountIncTax` | number |  |
| `supplierInvoice.trackingNumber` | string |  |
| `supplierInvoice.type` | string |  |

## Native endpoint

Through the native Ascora API, this operation is `GET /SupplierInvoices/SupplierInvoice/{{id}}` (base URL `https://api.ascora.com.au`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-supplier-invoice.md) for the provider-specific parameters and requirements.

