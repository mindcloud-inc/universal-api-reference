# QuestionPro Surveys: Get Questions



```
POST https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a QuestionPro Surveys `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyId": "13483869"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/questionProSurveys/actions/get-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `surveyId` | number | yes | The QuestionPro survey ID. Example: `13483869`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `languageId` | number | no | Optional QuestionPro language ID for localized question content. Example: `0`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "address": {},
      "anchor": {},
      "answers": [
        {}
      ],
      "code": "string",
      "columns": [
        {}
      ],
      "email": {},
      "firstName": {},
      "lastName": {},
      "matrixType": "string",
      "mobileRendering": true,
      "notApplicableAnswer": true,
      "orderNumber": 1,
      "phone": {},
      "questionID": 1,
      "randomizedRows": true,
      "required": true,
      "rows": [
        {}
      ],
      "text": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `address` | object | Address field metadata for contact information questions when present. |
| `anchor` | object | Anchor labels and metadata for matrix-style questions when present. |
| `answers` | array<object> | Answer options when the question has fixed answers. |
| `code` | string | The provider-defined question code. |
| `columns` | array<object> | Matrix question columns when present. |
| `email` | object | Email field metadata for contact information questions when present. |
| `firstName` | object | First-name row metadata for contact information questions when present. |
| `lastName` | object | Last-name row metadata for contact information questions when present. |
| `matrixType` | string | The matrix rendering type when present. |
| `mobileRendering` | boolean | Whether the question is configured for mobile rendering when present. |
| `notApplicableAnswer` | boolean | Whether the question includes a not-applicable answer option when present. |
| `orderNumber` | number | The display order of the question within the survey. |
| `phone` | object | Phone field metadata for contact information questions when present. |
| `questionID` | number | The QuestionPro question ID. |
| `randomizedRows` | boolean | Whether matrix rows are randomized when present. |
| `required` | boolean | Whether the question is required. |
| `rows` | array<object> | Matrix or multi-row question rows when present. |
| `text` | string | The question text. |
| `type` | string | The QuestionPro question type. |

## Native endpoint

Through the native QuestionPro Surveys API, this operation is `GET surveys/:surveyId/questions` (base URL `https://api.questionpro.com/a/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-questions.md) for the provider-specific parameters and requirements.

