# QuestionPro Surveys: Get Survey Authentication



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey-authentication/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "13483869"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-survey-authentication/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyId": "13483869"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyId` | number | yes | The QuestionPro survey ID. Example: `13483869`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "folderID": 1,
      "name": "Ava Chen",
      "ownerID": 1,
      "surveyAuthentication": {},
      "surveyID": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `folderID` | number | The QuestionPro folder ID associated with the authentication configuration. |
| `name` | string | The survey name. |
| `ownerID` | number | The QuestionPro owner user ID. |
| `surveyAuthentication` | object | The survey authentication configuration. |
| `surveyID` | number | The QuestionPro survey ID. |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET surveys/:surveyId/authentication` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-survey-authentication.md) for the provider-specific parameters and requirements.

