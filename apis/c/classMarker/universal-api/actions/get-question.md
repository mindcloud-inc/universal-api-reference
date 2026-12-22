# ClassMarker: Get Question



```
POST https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/get-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ClassMarker `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/get-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/classMarker/actions/get-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionId` | number | yes | Numeric ClassMarker question ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "categoryId": 1,
      "correctFeedback": "string",
      "correctOptions": [
        [
          "string"
        ]
      ],
      "gradeStyle": "string",
      "incorrectFeedback": "string",
      "lastUpdatedTimestamp": 1,
      "options": {},
      "points": "string",
      "question": "string",
      "questionId": 1,
      "questionType": "string",
      "randomAnswers": true,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `categoryId` | number |  |
| `correctFeedback` | string |  |
| `correctOptions[]` | array<string> |  |
| `gradeStyle` | string |  |
| `incorrectFeedback` | string |  |
| `lastUpdatedTimestamp` | number |  |
| `options` | object |  |
| `points` | string |  |
| `question` | string |  |
| `questionId` | number |  |
| `questionType` | string |  |
| `randomAnswers` | boolean |  |
| `status` | string |  |

## Native endpoint

Through the native ClassMarker API, this operation is `GET /v1/questions/{question_id}.json` (base URL `https://api.classmarker.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-question.md) for the provider-specific parameters and requirements.

