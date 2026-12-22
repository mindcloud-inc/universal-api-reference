# QuestionPro Surveys: Get Answers



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-answers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-answers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionId": "158458653",
    "surveyId": "13483869"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-answers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionId": "158458653",
      "surveyId": "13483869"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionId` | number | yes | The QuestionPro question ID. Example: `158458653`. |
| `surveyId` | number | yes | The QuestionPro survey ID. Example: `13483869`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answerID": 1,
      "excludeRandomization": true,
      "hasNA": true,
      "hasOther": true,
      "orderNumber": 1,
      "text": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answerID` | number | The QuestionPro answer ID. |
| `excludeRandomization` | boolean | Whether this answer is excluded from randomization. |
| `hasNA` | boolean | Whether this answer represents a not-applicable option. |
| `hasOther` | boolean | Whether this answer captures free-form other text. |
| `orderNumber` | number | The display order of the answer option. |
| `text` | string | The answer text. |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET surveys/:surveyId/questions/:questionId/answers` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-answers.md) for the provider-specific parameters and requirements.

