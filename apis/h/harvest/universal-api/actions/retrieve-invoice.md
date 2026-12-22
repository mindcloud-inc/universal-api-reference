# Harvest: Retrieve Invoice

Retrieves an invoice from Harvest.

```
POST https://connect.mindcloud.co/v2/universal/apps/harvest/actions/retrieve-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Harvest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harvest/actions/retrieve-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harvest/actions/retrieve-invoice/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "client": {},
      "clientKey": "string",
      "closedAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "creator": {},
      "currency": "string",
      "discount": 1,
      "discountAmount": 1,
      "dueAmount": 1,
      "dueDate": "2026-05-07T12:00:00.000Z",
      "estimate": {},
      "id": 1,
      "issueDate": "2026-05-07T12:00:00.000Z",
      "lineItems": [
        {}
      ],
      "notes": "string",
      "number": "string",
      "paidAt": "2026-05-07T12:00:00.000Z",
      "paidDate": "2026-05-07T12:00:00.000Z",
      "paymentOptions": [
        "string"
      ],
      "paymentTerm": "string",
      "periodEnd": "2026-05-07T12:00:00.000Z",
      "periodStart": "2026-05-07T12:00:00.000Z",
      "purchaseOrder": "string",
      "recurringInvoiceId": 1,
      "retainer": {},
      "sentAt": "2026-05-07T12:00:00.000Z",
      "state": "string",
      "subject": "string",
      "tax": 1,
      "tax2": 1,
      "tax2Amount": 1,
      "taxAmount": 1,
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `client` | object |  |
| `clientKey` | string |  |
| `closedAt` | date |  |
| `createdAt` | date |  |
| `creator` | object |  |
| `currency` | string |  |
| `discount` | number |  |
| `discountAmount` | number |  |
| `dueAmount` | number |  |
| `dueDate` | date |  |
| `estimate` | object |  |
| `id` | number |  |
| `issueDate` | date |  |
| `lineItems` | array<object> |  |
| `notes` | string |  |
| `number` | string |  |
| `paidAt` | date |  |
| `paidDate` | date |  |
| `paymentOptions` | array<string> |  |
| `paymentTerm` | string |  |
| `periodEnd` | date |  |
| `periodStart` | date |  |
| `purchaseOrder` | string |  |
| `recurringInvoiceId` | number |  |
| `retainer` | object |  |
| `sentAt` | date |  |
| `state` | string |  |
| `subject` | string |  |
| `tax` | number |  |
| `tax2` | number |  |
| `tax2Amount` | number |  |
| `taxAmount` | number |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Harvest API, this operation is `GET /v2/invoices/:id` (base URL `https://api.harvestapp.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-invoice.md) for the provider-specific parameters and requirements.

