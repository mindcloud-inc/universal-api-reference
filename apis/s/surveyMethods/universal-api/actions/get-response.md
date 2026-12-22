# SurveyMethods: Get Response



```
POST https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-response/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SurveyMethods `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-response/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "surveyCode": "string",
    "responseCode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/surveyMethods/actions/get-response/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "surveyCode": "string",
      "responseCode": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `surveyCode` | string | yes | SurveyMethods survey code. |
| `responseCode` | string | yes | SurveyMethods response code. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "questions": [
        {
          "answer": [
            {
              "additional_comments": {
                "text": "string",
                "value": "string"
              },
              "value": "string"
            }
          ],
          "question_code": "string",
          "question_text": "string"
        }
      ],
      "rowcount": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `questions` | array<object> |  |
| `questions[].answer` | array<object> |  |
| `questions[].answer[].additional_comments` | object |  |
| `questions[].answer[].additional_comments.text` | string |  |
| `questions[].answer[].additional_comments.value` | string |  |
| `questions[].answer[].value` | string |  |
| `questions[].question_code` | string |  |
| `questions[].question_text` | string |  |
| `rowcount` | number |  |
| `status` | string |  |

## Native endpoint

Through the native SurveyMethods API, this operation is `GET /:loginId/:apiKey/responses/:surveyCode/detail/:responseCode/` (base URL `https://api.surveymethods.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-response.md) for the provider-specific parameters and requirements.

