# SmartSurvey: Send Survey Invitation Batch

Sends a SmartSurvey invitation to multiple recipients.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/send-survey-invitation-batch/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/send-survey-invitation-batch/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "invitationId": 1,
    "contacts[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/send-survey-invitation-batch/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "invitationId": 1,
      "contacts[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | The survey id whose Invitation you are querying |
| `invitationId` | number | yes | The invitation id that you are querying |
| `contacts[]` | array<object> | yes | The list of contacts to send the invitation to |

## Response

```json
{
  "success": true,
  "data": [
    {
      "failed_contacts": {
        "contact": "string",
        "error_message": "string",
        "mail_user_id": 1,
        "name": "Ava Chen",
        "status_code": "string"
      },
      "message": "string",
      "validation_errors": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `failed_contacts` | array<object> |  |
| `failed_contacts.contact` | string |  |
| `failed_contacts.error_message` | string |  |
| `failed_contacts.mail_user_id` | number |  |
| `failed_contacts.name` | string |  |
| `failed_contacts.status_code` | string |  |
| `message` | string |  |
| `validation_errors` | object |  |

## Native endpoint

Through the native SmartSurvey API, this operation is `POST /surveys/{surveyId}/invitations/{invitationId}/send` (base URL `https://api.smartsurvey.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/send-survey-invitation-batch.md) for the provider-specific parameters and requirements.

