# Lightspeed Retail POS (X-Series): List Sales

Retrieves sales from Lightspeed Retail POS (X-Series).

```
POST https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/list-sales/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lightspeed Retail POS (X-Series) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/list-sales/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lightspeedRetailPOSXSeries/actions/list-sales/run', {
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
      "createdAt": "string",
      "customer": {},
      "customerId": "string",
      "deletedAt": "string",
      "id": "string",
      "invoiceNumber": "string",
      "invoiceSequence": "string",
      "lineItems": [
        {}
      ],
      "note": "string",
      "outletId": "string",
      "receiptNumber": "string",
      "receiptSequence": "string",
      "registerId": "string",
      "registerSaleAttributes": [
        "string"
      ],
      "registerSalePayments": [
        {}
      ],
      "registerSaleProducts": [
        {}
      ],
      "returnFor": "string",
      "saleDate": "string",
      "shortCode": "string",
      "state": "string",
      "status": "string",
      "taxes": [
        {}
      ],
      "taxName": "Ava Chen",
      "totalCost": "string",
      "totalLoyalty": "string",
      "totalPrice": "string",
      "totals": {},
      "totalTax": "string",
      "updatedAt": "string",
      "userId": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Creation timestamp. |
| `customer` | object | Embedded customer object when included. |
| `customerId` | string | Customer ID associated with the sale. |
| `deletedAt` | string | Deletion timestamp. |
| `id` | string | Sale ID from the sale object example. |
| `invoiceNumber` | string | Invoice number for the sale. |
| `invoiceSequence` | string | Invoice sequence value. |
| `lineItems` | array<object> | Line items array. |
| `note` | string | Sale note. |
| `outletId` | string | Outlet ID for the sale. |
| `receiptNumber` | string | Receipt number for the sale. |
| `receiptSequence` | string | Receipt sequence value. |
| `registerId` | string | Register ID for the sale. |
| `registerSaleAttributes` | array<string> | Sale attributes. |
| `registerSalePayments` | array<object> | Sale payments array. |
| `registerSaleProducts` | array<object> | Legacy sale line items array. |
| `returnFor` | string | Original sale ID when this is a return. |
| `saleDate` | string | Sale timestamp. |
| `shortCode` | string | Short sale code. |
| `state` | string | Current sale state. |
| `status` | string | Deprecated sale status. |
| `taxes` | array<object> | Tax breakdown array. |
| `taxName` | string | Tax name. |
| `totalCost` | string | Total sale cost. |
| `totalLoyalty` | string | Total loyalty amount. |
| `totalPrice` | string | Total sale price. |
| `totals` | object | Aggregated totals object. |
| `totalTax` | string | Total sale tax. |
| `updatedAt` | string | Update timestamp. |
| `userId` | string | User ID associated with the sale. |
| `userName` | string | User name associated with the sale. |

## Native endpoint

Through the native Lightspeed Retail POS (X-Series) API, this operation is `GET /api/2.0/sales` (base URL `https://{{credentials.authorizeRequest.domain_prefix}}.retail.lightspeed.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-sales.md) for the provider-specific parameters and requirements.

