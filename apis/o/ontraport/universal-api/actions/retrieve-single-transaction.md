# Ontraport: Retrieve Single Transaction

Retrieves a single transaction from Ontraport.

```
POST https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-single-transaction/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ontraport `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-single-transaction/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ontraport/actions/retrieve-single-transaction/run', {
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
| `id` | number | yes | The transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "balance": "string",
      "bindex": "string",
      "ccId": "string",
      "city": "string",
      "closedDate": "2026-05-07T12:00:00.000Z",
      "contactId": "string",
      "contactName": "Ava Chen",
      "county": "string",
      "currency": "string",
      "customerNote": "string",
      "date": "2026-05-07T12:00:00.000Z",
      "dlm": "2026-05-07T12:00:00.000Z",
      "dueDate": "2026-05-07T12:00:00.000Z",
      "externalOrderId": "string",
      "formId": "string",
      "gatewayId": "string",
      "hasRefunded": "string",
      "hidden": "string",
      "id": "string",
      "internalNote": "string",
      "invoiceDate": "2026-05-07T12:00:00.000Z",
      "lastRechargeDate": "2026-05-07T12:00:00.000Z",
      "lpId": "string",
      "offerData": "string",
      "oprid": "string",
      "orderId": "string",
      "origTransAmount": "string",
      "owner": "string",
      "recharge": "string",
      "rechargeAttempts": "string",
      "shipping": "string",
      "state": "string",
      "status": "string",
      "stripeTaxCalculationId": "string",
      "stripeTaxTransactionId": "string",
      "subtotal": "string",
      "tax": "string",
      "taxCity": "string",
      "taxCounty": "string",
      "taxState": "string",
      "templateId": "string",
      "total": "string",
      "totalPaid": "string",
      "type": "string",
      "uniqueId": "string",
      "zip": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `balance` | string |  |
| `bindex` | string |  |
| `ccId` | string |  |
| `city` | string |  |
| `closedDate` | date |  |
| `contactId` | string |  |
| `contactName` | string |  |
| `county` | string |  |
| `currency` | string |  |
| `customerNote` | string |  |
| `date` | date |  |
| `dlm` | date |  |
| `dueDate` | date |  |
| `externalOrderId` | string |  |
| `formId` | string |  |
| `gatewayId` | string |  |
| `hasRefunded` | string |  |
| `hidden` | string |  |
| `id` | string |  |
| `internalNote` | string |  |
| `invoiceDate` | date |  |
| `lastRechargeDate` | date |  |
| `lpId` | string |  |
| `offerData` | string |  |
| `oprid` | string |  |
| `orderId` | string |  |
| `origTransAmount` | string |  |
| `owner` | string |  |
| `recharge` | string |  |
| `rechargeAttempts` | string |  |
| `shipping` | string |  |
| `state` | string |  |
| `status` | string |  |
| `stripeTaxCalculationId` | string |  |
| `stripeTaxTransactionId` | string |  |
| `subtotal` | string |  |
| `tax` | string |  |
| `taxCity` | string |  |
| `taxCounty` | string |  |
| `taxState` | string |  |
| `templateId` | string |  |
| `total` | string |  |
| `totalPaid` | string |  |
| `type` | string |  |
| `uniqueId` | string |  |
| `zip` | string |  |

## Native endpoint

Through the native Ontraport API, this operation is `GET /Transaction` (base URL `https://api.ontraport.com/1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-single-transaction.md) for the provider-specific parameters and requirements.

