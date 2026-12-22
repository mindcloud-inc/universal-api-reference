# IntakeQ: Get Invoice

Retrieves an invoice from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-invoice/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-invoice/run', {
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
| `invoiceId` | string | yes | The IntakeQ invoice ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amountDue": 1,
      "amountPaid": 1,
      "clientEmail": "ava@example.com",
      "clientId": "string",
      "clientIdNumber": 1,
      "clientName": "Ava Chen",
      "currencyIso": "string",
      "dateCreated": 1,
      "diagnosisList": [
        "string"
      ],
      "dueDate": 1,
      "id": "string",
      "issuedDate": 1,
      "items": [
        {}
      ],
      "lastModified": 1,
      "number": 1,
      "payments": [
        {}
      ],
      "status": "string",
      "subTotal": 1,
      "totalAmount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amountDue` | number |  |
| `amountPaid` | number |  |
| `clientEmail` | string |  |
| `clientId` | string |  |
| `clientIdNumber` | number |  |
| `clientName` | string |  |
| `currencyIso` | string |  |
| `dateCreated` | number |  |
| `diagnosisList` | array<string> |  |
| `dueDate` | number |  |
| `id` | string |  |
| `issuedDate` | number |  |
| `items` | array<object> |  |
| `lastModified` | number |  |
| `number` | number |  |
| `payments` | array<object> |  |
| `status` | string |  |
| `subTotal` | number |  |
| `totalAmount` | number |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /invoices/{invoiceId}` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

