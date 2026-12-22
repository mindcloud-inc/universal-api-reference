# IntakeQ: Query Invoices

Retrieves invoices from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-invoices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-invoices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/query-invoices/run', {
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
      "amountDue": 1,
      "amountPaid": 1,
      "clientEmail": "ava@example.com",
      "clientIdNumber": 1,
      "clientName": "Ava Chen",
      "currencyIso": "string",
      "dateCreated": 1,
      "dueDate": 1,
      "id": "string",
      "issuedDate": 1,
      "items": [
        {}
      ],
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
| `clientIdNumber` | number |  |
| `clientName` | string |  |
| `currencyIso` | string |  |
| `dateCreated` | number |  |
| `dueDate` | number |  |
| `id` | string |  |
| `issuedDate` | number |  |
| `items` | array<object> |  |
| `number` | number |  |
| `payments` | array<object> |  |
| `status` | string |  |
| `subTotal` | number |  |
| `totalAmount` | number |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /invoices` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-invoices.md) for the provider-specific parameters and requirements.

