# snapADDY: List Questionnaire Participants



```
POST https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-questionnaire-participants/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a snapADDY `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-questionnaire-participants/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionnaireId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/snapADDY/actions/list-questionnaire-participants/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionnaireId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionnaireId` | string | yes | Questionnaire identifier |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of participants to return |
| `page` | number | no | Page number |
| `filter` | string | no | Filter expression |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answerOptions": [
        {}
      ],
      "answers": [
        {}
      ],
      "groups": [
        {}
      ],
      "participantIds": [
        "string"
      ],
      "participants": [
        {}
      ],
      "participantsCount": 1,
      "questionnaires": [
        {}
      ],
      "questionOptions": [
        {}
      ],
      "questions": [
        {}
      ],
      "reports": [
        {}
      ],
      "reportsCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answerOptions` | array<object> |  |
| `answers` | array<object> |  |
| `groups` | array<object> |  |
| `participantIds` | array<string> |  |
| `participants` | array<object> |  |
| `participantsCount` | number |  |
| `questionnaires` | array<object> |  |
| `questionOptions` | array<object> |  |
| `questions` | array<object> |  |
| `reports` | array<object> |  |
| `reportsCount` | number |  |

## Native endpoint

Through the native snapADDY API, this operation is `GET /visitreport/v1/backend/questionnaires/:questionnaireId/participants/all` (base URL `https://api.snapaddy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-questionnaire-participants.md) for the provider-specific parameters and requirements.

