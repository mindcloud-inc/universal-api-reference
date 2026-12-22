# IntakeQ: Get Intake Form

Retrieves an intake form from IntakeQ.

```
POST https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-intake-form/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a IntakeQ `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-intake-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "intakeId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/intakeQ/actions/get-intake-form/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "intakeId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `intakeId` | string | yes | The IntakeQ intake form ID. |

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
      "consentForms": [
        {}
      ],
      "dateCreated": 1,
      "dateSubmitted": 1,
      "externalClientId": "string",
      "id": "string",
      "practitioner": "string",
      "practitionerName": "Ava Chen",
      "questionnaireName": "Ava Chen",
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
| `consentForms` | array<object> |  |
| `dateCreated` | number |  |
| `dateSubmitted` | number |  |
| `externalClientId` | string |  |
| `id` | string |  |
| `practitioner` | string |  |
| `practitionerName` | string |  |
| `questionnaireName` | string |  |
| `questions` | array<object> |  |
| `status` | string |  |

## Native endpoint

Through the native IntakeQ API, this operation is `GET /intakes/{intakeId}` (base URL `https://intakeq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-intake-form.md) for the provider-specific parameters and requirements.

