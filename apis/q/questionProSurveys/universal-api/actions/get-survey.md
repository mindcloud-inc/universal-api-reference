# QuestionPro Surveys: Get Survey



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "1234567"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "1234567"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | The QuestionPro survey ID. Example: `1234567`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "abbs": true,
      "completedResponses": 1,
      "completedText": "string",
      "creationDate": "string",
      "expiryDate": "string",
      "folderID": 1,
      "hasScoringLogic": true,
      "inactiveText": "string",
      "lastResponseReceived": "string",
      "logoUrl": "https://example.com",
      "modifiedDate": "string",
      "name": "Ava Chen",
      "ownerID": 1,
      "quotaOverlimitText": "string",
      "responseQuota": 1,
      "saveAndContinue": true,
      "startedResponses": 1,
      "status": "string",
      "surveyFinishMode": 1,
      "surveyID": 1,
      "surveyLanguages": [
        {}
      ],
      "terminatedResponses": 1,
      "terminatedText": "string",
      "thankYouMessage": "string",
      "url": "https://example.com",
      "viewedResponses": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `abbs` | boolean |  |
| `completedResponses` | number |  |
| `completedText` | string |  |
| `creationDate` | string |  |
| `expiryDate` | string |  |
| `folderID` | number |  |
| `hasScoringLogic` | boolean |  |
| `inactiveText` | string |  |
| `lastResponseReceived` | string |  |
| `logoUrl` | string |  |
| `modifiedDate` | string |  |
| `name` | string |  |
| `ownerID` | number |  |
| `quotaOverlimitText` | string |  |
| `responseQuota` | number |  |
| `saveAndContinue` | boolean |  |
| `startedResponses` | number |  |
| `status` | string |  |
| `surveyFinishMode` | number |  |
| `surveyID` | number |  |
| `surveyLanguages` | array<object> |  |
| `terminatedResponses` | number |  |
| `terminatedText` | string |  |
| `thankYouMessage` | string |  |
| `url` | string |  |
| `viewedResponses` | number |  |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET surveys/:surveyId` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey.md) for the provider-specific parameters and requirements.

