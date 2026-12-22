# SmartSurvey: Get Survey Invitation Fields

Retrieves custom fields for a SmartSurvey invitation.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/get-survey-invitation-fields/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SmartSurvey `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/get-survey-invitation-fields/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": 1,
    "invitationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartSurvey/actions/get-survey-invitation-fields/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": 1,
      "invitationId": 1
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
| `invitationId` | number | yes | The invitation whose fields you are querying |

## Response

```json
{
  "success": true,
  "data": [
    {
      "help_text": "string",
      "key": "string",
      "label": "string",
      "required": true,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `help_text` | string |  |
| `key` | string |  |
| `label` | string |  |
| `required` | boolean |  |
| `type` | string |  |

## Native endpoint

Through the native SmartSurvey API, this operation is `GET /surveys/{surveyId}/invitations/{invitationId}/fields` (base URL `https://api.smartsurvey.io/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-invitation-fields.md) for the provider-specific parameters and requirements.

