# Microsoft Dynamics 365 BC: Get Sales Order



```
POST https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/get-sales-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Microsoft Dynamics 365 BC `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/get-sales-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "companyId": "string",
    "salesOrderId": "5d115c9c-44e3-ea11-bb43-000d3a2feca1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/microsoftDynamics365BC/actions/get-sales-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "companyId": "string",
      "salesOrderId": "5d115c9c-44e3-ea11-bb43-000d3a2feca1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `companyId` | list<string> | yes | The Business Central company that holds the sales order. |
| `salesOrderId` | string | yes | The sales order's system ID (GUID), not the order number. Example: `5d115c9c-44e3-ea11-bb43-000d3a2feca1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billToAddressLine1": "string",
      "billToAddressLine2": "string",
      "billToCity": "string",
      "billToCountry": "string",
      "billToCustomerId": "string",
      "billToCustomerNumber": "string",
      "billToName": "Ava Chen",
      "billToPostCode": "string",
      "billToState": "string",
      "currencyCode": "string",
      "currencyId": "string",
      "customerId": "string",
      "customerName": "Ava Chen",
      "customerNumber": "string",
      "discountAmount": 1,
      "discountAppliedBeforeTax": true,
      "email": "ava@example.com",
      "externalDocumentNumber": "string",
      "fullyShipped": true,
      "id": "string",
      "lastModifiedDateTime": "2026-05-07T12:00:00.000Z",
      "number": "string",
      "orderDate": "2026-05-07T12:00:00.000Z",
      "partialShipping": true,
      "paymentTermsId": "string",
      "phoneNumber": "string",
      "postingDate": "2026-05-07T12:00:00.000Z",
      "pricesIncludeTax": true,
      "requestedDeliveryDate": "2026-05-07T12:00:00.000Z",
      "salesperson": "string",
      "sellToAddressLine1": "string",
      "sellToAddressLine2": "string",
      "sellToCity": "string",
      "sellToCountry": "string",
      "sellToPostCode": "string",
      "sellToState": "string",
      "shipmentMethodId": "string",
      "shipToAddressLine1": "string",
      "shipToAddressLine2": "string",
      "shipToCity": "string",
      "shipToContact": "string",
      "shipToCountry": "string",
      "shipToName": "Ava Chen",
      "shipToPostCode": "string",
      "shipToState": "string",
      "shortcutDimension1Code": "string",
      "shortcutDimension2Code": "string",
      "status": "string",
      "totalAmountExcludingTax": 1,
      "totalAmountIncludingTax": 1,
      "totalTaxAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billToAddressLine1` | string |  |
| `billToAddressLine2` | string |  |
| `billToCity` | string |  |
| `billToCountry` | string |  |
| `billToCustomerId` | string |  |
| `billToCustomerNumber` | string |  |
| `billToName` | string |  |
| `billToPostCode` | string |  |
| `billToState` | string |  |
| `currencyCode` | string |  |
| `currencyId` | string |  |
| `customerId` | string |  |
| `customerName` | string |  |
| `customerNumber` | string |  |
| `discountAmount` | number |  |
| `discountAppliedBeforeTax` | boolean |  |
| `email` | string |  |
| `externalDocumentNumber` | string |  |
| `fullyShipped` | boolean |  |
| `id` | string |  |
| `lastModifiedDateTime` | date |  |
| `number` | string |  |
| `orderDate` | date |  |
| `partialShipping` | boolean |  |
| `paymentTermsId` | string |  |
| `phoneNumber` | string |  |
| `postingDate` | date |  |
| `pricesIncludeTax` | boolean |  |
| `requestedDeliveryDate` | date |  |
| `salesperson` | string |  |
| `sellToAddressLine1` | string |  |
| `sellToAddressLine2` | string |  |
| `sellToCity` | string |  |
| `sellToCountry` | string |  |
| `sellToPostCode` | string |  |
| `sellToState` | string |  |
| `shipmentMethodId` | string |  |
| `shipToAddressLine1` | string |  |
| `shipToAddressLine2` | string |  |
| `shipToCity` | string |  |
| `shipToContact` | string |  |
| `shipToCountry` | string |  |
| `shipToName` | string |  |
| `shipToPostCode` | string |  |
| `shipToState` | string |  |
| `shortcutDimension1Code` | string |  |
| `shortcutDimension2Code` | string |  |
| `status` | string |  |
| `totalAmountExcludingTax` | number |  |
| `totalAmountIncludingTax` | number |  |
| `totalTaxAmount` | number |  |

## Native endpoint

Through the native Microsoft Dynamics 365 BC API, this operation is `GET v2.0/companies(:companyId)/salesOrders(:salesOrderId)` (base URL `https://api.businesscentral.dynamics.com/v2.0/{{credentials.tenantId}}/{{credentials.environment}}/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sales-order.md) for the provider-specific parameters and requirements.

