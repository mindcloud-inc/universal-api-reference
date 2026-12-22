# IntakeQ: Get Treatment Note

Retrieves a treatment note from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-treatment-note/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-treatment-note/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "noteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-treatment-note/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "noteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `noteId` | string | yes | The IntakeQ treatment note ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "appointmentId": "string",
      "clientEmail": "ava@example.com",
      "clientId": 1,
      "clientName": "Ava Chen",
      "date": 1,
      "id": "string",
      "noteName": "Ava Chen",
      "practitionerEmail": "ava@example.com",
      "practitionerId": "string",
      "practitionerName": "Ava Chen",
      "questions": [
        {}
      ],
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `appointmentId` | string |  |
| `clientEmail` | string |  |
| `clientId` | number |  |
| `clientName` | string |  |
| `date` | number |  |
| `id` | string |  |
| `noteName` | string |  |
| `practitionerEmail` | string |  |
| `practitionerId` | string |  |
| `practitionerName` | string |  |
| `questions` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /notes/{noteId}` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-treatment-note.md) for the provider-specific parameters and requirements.

