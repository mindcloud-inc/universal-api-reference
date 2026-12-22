# Cin7 Core: List Sales



```
POST https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-sales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cin7 Core `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-sales/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cin7core/actions/list-sales/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `Search` | string | no |  |
| `CreatedSince` | string | no |  |
| `UpdatedSince` | string | no |  |
| `OrderStatus` | string | no |  |
| `ExternalID` | string | no |  |
| `Status` | string | no |  |
| `orderLocationID` | string | no |  |
| `combinedPickStatus` | string | no |  |
| `status` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "baseCurrency": "string",
      "combinedInvoiceStatus": "string",
      "combinedPackingStatus": "string",
      "combinedPaymentStatus": "string",
      "combinedPaymentTotal": 1,
      "combinedPickingStatus": "string",
      "combinedShippingStatus": "string",
      "combinedTrackingNumbers": "string",
      "creditNoteNumber": {},
      "creditNoteStatus": "string",
      "customer": "string",
      "customerCurrency": "string",
      "customerID": "string",
      "customerReference": "string",
      "externalID": "string",
      "fulFilmentStatus": "string",
      "invoiceAmount": 1,
      "invoiceDate": "string",
      "invoiceDueDate": "string",
      "invoiceNumber": "string",
      "orderDate": "string",
      "orderLocationID": "string",
      "orderNumber": "string",
      "orderStatus": "string",
      "paidAmount": 1,
      "quoteStatus": "string",
      "restockStatus": "string",
      "saleID": "string",
      "saleInvoicesTotalAmount": 1,
      "shipBy": "string",
      "sourceChannel": "string",
      "status": "string",
      "type": "string",
      "updated": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `baseCurrency` | string |  |
| `combinedInvoiceStatus` | string |  |
| `combinedPackingStatus` | string |  |
| `combinedPaymentStatus` | string |  |
| `combinedPaymentTotal` | number |  |
| `combinedPickingStatus` | string |  |
| `combinedShippingStatus` | string |  |
| `combinedTrackingNumbers` | string |  |
| `creditNoteNumber` | object |  |
| `creditNoteStatus` | string |  |
| `customer` | string |  |
| `customerCurrency` | string |  |
| `customerID` | string |  |
| `customerReference` | string |  |
| `externalID` | string |  |
| `fulFilmentStatus` | string |  |
| `invoiceAmount` | number |  |
| `invoiceDate` | string |  |
| `invoiceDueDate` | string |  |
| `invoiceNumber` | string |  |
| `orderDate` | string |  |
| `orderLocationID` | string |  |
| `orderNumber` | string |  |
| `orderStatus` | string |  |
| `paidAmount` | number |  |
| `quoteStatus` | string |  |
| `restockStatus` | string |  |
| `saleID` | string |  |
| `saleInvoicesTotalAmount` | number |  |
| `shipBy` | string |  |
| `sourceChannel` | string |  |
| `status` | string |  |
| `type` | string |  |
| `updated` | string |  |

## Native endpoint

Through the native Cin7 Core API, this operation is `GET saleList` (base URL `https://inventory.dearsystems.com/externalapi/v2/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-sales.md) for the provider-specific parameters and requirements.

