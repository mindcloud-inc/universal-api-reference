# Docage: Get Transaction By ID

Retrieves a transaction from Docage by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-transaction-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Docage `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-transaction-by-id/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/docage/actions/get-transaction-by-id/run', {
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
| `id` | string | yes | The Docage transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "CompletionEmailSubject": "ava@example.com",
      "DaysBeforeEnding": 1,
      "EndDate": "string",
      "FormEmailSubject": "ava@example.com",
      "InvitationEmailBody": "ava@example.com",
      "InvitationEmailSubject": "ava@example.com",
      "IsTest": true,
      "MaximumReminders": 1,
      "Name": "Ava Chen",
      "RefusalEmailSubject": "ava@example.com",
      "Reminder": 1,
      "ReminderEmailBody": "ava@example.com",
      "ReminderEmailSubject": "ava@example.com",
      "SalePrice": 1,
      "SignatureEmailSubject": "ava@example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `CompletionEmailSubject` | string |  |
| `DaysBeforeEnding` | number |  |
| `EndDate` | string |  |
| `FormEmailSubject` | string |  |
| `InvitationEmailBody` | string |  |
| `InvitationEmailSubject` | string |  |
| `IsTest` | boolean |  |
| `MaximumReminders` | number |  |
| `Name` | string |  |
| `RefusalEmailSubject` | string |  |
| `Reminder` | number |  |
| `ReminderEmailBody` | string |  |
| `ReminderEmailSubject` | string |  |
| `SalePrice` | number |  |
| `SignatureEmailSubject` | string |  |

## Native endpoint

Through the native Docage API, this operation is `GET /Transactions/ById/:id` (base URL `https://api.docage.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-by-id.md) for the provider-specific parameters and requirements.

