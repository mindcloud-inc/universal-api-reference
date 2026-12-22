# Recurly: Fetch Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Recurly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "invoiceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/recurly/actions/fetch-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "invoiceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `invoiceId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "account": {},
      "address": {},
      "balance": 1,
      "billingInfoId": "string",
      "businessEntityId": "string",
      "closedAt": "2026-05-07T12:00:00.000Z",
      "collectionMethod": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creditPayments": [
        {}
      ],
      "currency": "string",
      "customerNotes": "string",
      "discount": 1,
      "dueAt": "2026-05-07T12:00:00.000Z",
      "dunningCampaignId": "string",
      "dunningEventsSent": 1,
      "finalDunningEvent": true,
      "gatewayCode": "string",
      "hasMoreLineItems": true,
      "id": "string",
      "lineItems": [
        {}
      ],
      "netTerms": 1,
      "netTermsType": "string",
      "number": "string",
      "object": "string",
      "origin": "string",
      "paid": 1,
      "poNumber": "string",
      "previousInvoiceId": "string",
      "referenceOnlyCurrencyConversion": {},
      "refundableAmount": 1,
      "shippingAddress": {},
      "state": "string",
      "subscriptionIds": [
        "string"
      ],
      "subtotal": 1,
      "subtotalAfterDiscount": 1,
      "tax": 1,
      "taxInfo": {},
      "termsAndConditions": "string",
      "total": 1,
      "transactions": [
        {}
      ],
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "usedTaxService": true,
      "uuid": "string",
      "vatNumber": "string",
      "vatReverseChargeNotes": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `account` | object |  |
| `address` | object |  |
| `balance` | number |  |
| `billingInfoId` | string |  |
| `businessEntityId` | string |  |
| `closedAt` | date |  |
| `collectionMethod` | string |  |
| `createdAt` | date |  |
| `creditPayments` | array<object> |  |
| `currency` | string |  |
| `customerNotes` | string |  |
| `discount` | number |  |
| `dueAt` | date |  |
| `dunningCampaignId` | string |  |
| `dunningEventsSent` | number |  |
| `finalDunningEvent` | boolean |  |
| `gatewayCode` | string |  |
| `hasMoreLineItems` | boolean |  |
| `id` | string |  |
| `lineItems` | array<object> |  |
| `netTerms` | number |  |
| `netTermsType` | string |  |
| `number` | string |  |
| `object` | string |  |
| `origin` | string |  |
| `paid` | number |  |
| `poNumber` | string |  |
| `previousInvoiceId` | string |  |
| `referenceOnlyCurrencyConversion` | object |  |
| `refundableAmount` | number |  |
| `shippingAddress` | object |  |
| `state` | string |  |
| `subscriptionIds` | array<string> |  |
| `subtotal` | number |  |
| `subtotalAfterDiscount` | number |  |
| `tax` | number |  |
| `taxInfo` | object |  |
| `termsAndConditions` | string |  |
| `total` | number |  |
| `transactions` | array<object> |  |
| `type` | string |  |
| `updatedAt` | date |  |
| `usedTaxService` | boolean |  |
| `uuid` | string |  |
| `vatNumber` | string |  |
| `vatReverseChargeNotes` | string |  |

## Native endpoint

Through the native Recurly API, this operation is `GET /invoices/:invoice_id` (base URL `https://v3.recurly.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/fetch-invoice.md) for the provider-specific parameters and requirements.

