# Rillion Prime Pay Universal API Examples

These examples use the MindCloud API key and Rillion Prime Pay connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Payments



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/list-payments/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "company": "string",
      "companyName": "Ava Chen",
      "currency": "string",
      "currentPaymentProviderStage": "string",
      "currentPaymentProviderStatus": "string",
      "details": {
        "checkImageUrl": {},
        "clearingDate": "string",
        "foreignAmountMinorUnits": {},
        "fxCurrency": {},
        "fxRate": {},
        "instrumentNumber": "string",
        "issuedDate": "string",
        "reconciliationId": "string",
        "trackingId": "string",
        "usdAmount": {}
      },
      "discountAmount": 1,
      "discountApplied": true,
      "discountDate": {},
      "dueDate": "string",
      "events": [
        {
          "amountCents": 1,
          "category": "string",
          "description": "string",
          "eventCode": "string",
          "eventName": "Ava Chen",
          "method": "string",
          "stage": "string",
          "status": "string",
          "timestamp": "string"
        }
      ],
      "externalId": {},
      "externalSource": {},
      "fxRate": {},
      "fxRateRetrievedAt": {},
      "fxRateType": "string",
      "id": "string",
      "invoiceDate": "string",
      "invoiceNumber": "string",
      "lastInvoiceApprovalDate": "string",
      "lastInvoiceApproverNames": "Ava Chen",
      "paymentDate": "string",
      "paymentMethod": "string",
      "paymentReferenceId": "string",
      "paymentSentByName": "Ava Chen",
      "paymentSentOnDate": "string",
      "paymentStatus": "string",
      "paymentStatusLastChangeDate": "string",
      "processingDates": {
        "fundingReceivedByProviderDate": "string",
        "paymentSettledDate": "string",
        "sentFromProviderDate": "string",
        "sentToProviderDate": "string"
      },
      "scheduleDate": "string",
      "supplier": "string",
      "supplierInvoiceNo": "string",
      "supplierName": "Ava Chen",
      "supplierStatus": "string",
      "usdAmount": 1,
      "voucherNo": "string",
      "voucherSeries": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Payments action reference](actions/list-payments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rillionPrime/latest/actions/list-payments).

## Approve Payments



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/approve-payments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "paymentIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rillionPrime/actions/approve-payments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "paymentIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "failed": {
        "duplicateStatus": 1
      },
      "successfull": 1
    }
  ],
  "meta": {}
}
```

See the full [Approve Payments action reference](actions/approve-payments.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rillionPrime/latest/actions/approve-payments).
