# Syntage: Get Invoice Payment

Retrieves an invoice payment from Syntage.

```
POST https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-invoice-payment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Syntage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-invoice-payment/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/syntage/actions/get-invoice-payment/run', {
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
| `id` | string | yes | The invoice payment identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "@id": "string",
      "@type": "string",
      "amount": 1,
      "batchPayment": "string",
      "canceledAt": "2026-05-07T12:00:00.000Z",
      "createdAt": "string",
      "currency": "string",
      "exchangeRate": 1,
      "id": "string",
      "installment": 1,
      "invoice": "string",
      "invoiceUuid": "string",
      "outstandingBalance": 1,
      "previousBalance": 1,
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `@id` | string |  |
| `@type` | string |  |
| `amount` | number |  |
| `batchPayment` | string |  |
| `canceledAt` | date |  |
| `createdAt` | string |  |
| `currency` | string |  |
| `exchangeRate` | number |  |
| `id` | string |  |
| `installment` | number |  |
| `invoice` | string |  |
| `invoiceUuid` | string |  |
| `outstandingBalance` | number |  |
| `previousBalance` | number |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Syntage API, this operation is `GET /invoices/payments/:id` (base URL `https://api.sandbox.syntage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice-payment.md) for the provider-specific parameters and requirements.

