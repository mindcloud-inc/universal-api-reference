# Microsoft Dynamics 365 BC: List Purchase Order Lines



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/list-purchase-order-lines/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/list-purchase-order-lines/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string",
    "purchaseOrderId": "5d115c9c-44e3-ea11-bb43-000d3a2feca1"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/list-purchase-order-lines/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string",
      "purchaseOrderId": "5d115c9c-44e3-ea11-bb43-000d3a2feca1"
    },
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
| `companyId` | list<string> | yes | The Business Central company that holds the purchase order. |
| `purchaseOrderId` | string | yes | The purchase order's system ID (GUID), not the order number. Example: `5d115c9c-44e3-ea11-bb43-000d3a2feca1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountId": "string",
      "amountExcludingTax": 1,
      "amountIncludingTax": 1,
      "description": "string",
      "description2": "string",
      "directUnitCost": 1,
      "discountAmount": 1,
      "discountAppliedBeforeTax": true,
      "discountPercent": 1,
      "documentId": "string",
      "expectedReceiptDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "invoiceDiscountAllocation": 1,
      "invoicedQuantity": 1,
      "invoiceQuantity": 1,
      "itemId": "string",
      "itemVariantId": "string",
      "lineObjectNumber": "string",
      "lineType": "string",
      "locationId": "string",
      "netAmount": 1,
      "netAmountIncludingTax": 1,
      "netTaxAmount": 1,
      "quantity": 1,
      "receivedQuantity": 1,
      "receiveQuantity": 1,
      "sequence": 1,
      "taxCode": "string",
      "taxPercent": 1,
      "totalTaxAmount": 1,
      "unitOfMeasureCode": "string",
      "unitOfMeasureId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountId` | string |  |
| `amountExcludingTax` | number |  |
| `amountIncludingTax` | number |  |
| `description` | string |  |
| `description2` | string |  |
| `directUnitCost` | number |  |
| `discountAmount` | number |  |
| `discountAppliedBeforeTax` | boolean |  |
| `discountPercent` | number |  |
| `documentId` | string |  |
| `expectedReceiptDate` | date |  |
| `id` | string |  |
| `invoiceDiscountAllocation` | number |  |
| `invoicedQuantity` | number |  |
| `invoiceQuantity` | number |  |
| `itemId` | string |  |
| `itemVariantId` | string |  |
| `lineObjectNumber` | string |  |
| `lineType` | string |  |
| `locationId` | string |  |
| `netAmount` | number |  |
| `netAmountIncludingTax` | number |  |
| `netTaxAmount` | number |  |
| `quantity` | number |  |
| `receivedQuantity` | number |  |
| `receiveQuantity` | number |  |
| `sequence` | number |  |
| `taxCode` | string |  |
| `taxPercent` | number |  |
| `totalTaxAmount` | number |  |
| `unitOfMeasureCode` | string |  |
| `unitOfMeasureId` | string |  |

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `GET v2.0/companies(:companyId)/purchaseOrders(:purchaseOrderId)/purchaseOrderLines` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-purchase-order-lines.md) for the provider-specific parameters and requirements.

