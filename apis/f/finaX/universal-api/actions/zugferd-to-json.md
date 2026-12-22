# finaX: ZUGFeRD To JSON

Retrieves invoice JSON from a ZUGFeRD file in finaX.

```
POST https://connect.mindcloud.co/v2/universal/apps/finaX/actions/zugferd-to-json/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a finaX `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finaX/actions/zugferd-to-json/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finaX/actions/zugferd-to-json/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `file` | file | yes | ZUGFeRD invoice file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "additionalSupportingDocuments": [
        {}
      ],
      "buyer": {},
      "buyerAccountingReference": "string",
      "buyerReference": "string",
      "contractReference": "string",
      "deliveryInformation": {},
      "despatchAdviceReference": "string",
      "documentLevelAllowances": [
        {}
      ],
      "documentLevelCharges": [
        {}
      ],
      "documentTotals": {},
      "extension": true,
      "invoiceCurrencyCode": "string",
      "invoicedObjectIdentifier": {},
      "invoiceIssueDate": "string",
      "invoiceLine": [
        {}
      ],
      "invoiceNote": [
        {}
      ],
      "invoiceNumber": "string",
      "invoiceTypeCode": 1,
      "payee": {},
      "paymentDueDate": "string",
      "paymentInstructions": {},
      "paymentTerms": "string",
      "precedingInvoiceReference": [
        {}
      ],
      "processControl": {},
      "projectReference": "string",
      "purchaseOrderReference": "string",
      "receivingAdviceReference": "string",
      "salesOrderReference": "string",
      "seller": {},
      "sellerTaxRepresentativeParty": {},
      "tenderOrLotReference": "string",
      "thirdPartyPayment": [
        {}
      ],
      "validationMode": "string",
      "valueAddedTaxPointDate": "string",
      "valueAddedTaxPointDateCode": "string",
      "vatAccountingCurrencyCode": "string",
      "vatBreakdown": [
        {}
      ],
      "version": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `additionalSupportingDocuments` | array<object> |  |
| `buyer` | object |  |
| `buyerAccountingReference` | string |  |
| `buyerReference` | string |  |
| `contractReference` | string |  |
| `deliveryInformation` | object |  |
| `despatchAdviceReference` | string |  |
| `documentLevelAllowances` | array<object> |  |
| `documentLevelCharges` | array<object> |  |
| `documentTotals` | object |  |
| `extension` | boolean |  |
| `invoiceCurrencyCode` | string |  |
| `invoicedObjectIdentifier` | object |  |
| `invoiceIssueDate` | string |  |
| `invoiceLine` | array<object> |  |
| `invoiceNote` | array<object> |  |
| `invoiceNumber` | string |  |
| `invoiceTypeCode` | number |  |
| `payee` | object |  |
| `paymentDueDate` | string |  |
| `paymentInstructions` | object |  |
| `paymentTerms` | string |  |
| `precedingInvoiceReference` | array<object> |  |
| `processControl` | object |  |
| `projectReference` | string |  |
| `purchaseOrderReference` | string |  |
| `receivingAdviceReference` | string |  |
| `salesOrderReference` | string |  |
| `seller` | object |  |
| `sellerTaxRepresentativeParty` | object |  |
| `tenderOrLotReference` | string |  |
| `thirdPartyPayment` | array<object> |  |
| `validationMode` | string |  |
| `valueAddedTaxPointDate` | string |  |
| `valueAddedTaxPointDateCode` | string |  |
| `vatAccountingCurrencyCode` | string |  |
| `vatBreakdown` | array<object> |  |
| `version` | string |  |

## Native endpoint

Through the native finaX API, this operation is `POST /v1/json/zugferd/` (base URL `https://api.finax.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/zugferd-to-json.md) for the provider-specific parameters and requirements.

