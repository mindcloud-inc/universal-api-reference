# Testlify: Get Question

Retrieves a specific question from Testlify by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-question/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Testlify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-question/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "questionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testlify/actions/get-question/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "questionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `questionId` | string | yes | Question identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "answerSelectionType": "string",
      "checkedForGrammar": true,
      "classification": "string",
      "created": "string",
      "difficultyLevel": "string",
      "enableTestCase": true,
      "format": "string",
      "hasCorrectAnswer": true,
      "isMandatory": true,
      "isPreviewQuestion": true,
      "isScorableQuestion": true,
      "language": "string",
      "maximumScore": 1,
      "modified": "string",
      "question": "string",
      "recordingTime": 1,
      "reviewerStatus": "string",
      "score": 1,
      "showTypingResultToCandidate": true,
      "skill": "string",
      "skillId": "string",
      "source": "string",
      "sourceId": 1,
      "status": "string",
      "testLibraryId": "string",
      "testLibraryTitle": "string",
      "timeLimit": 1,
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string |  |
| `answerSelectionType` | string |  |
| `checkedForGrammar` | boolean |  |
| `classification` | string |  |
| `created` | string |  |
| `difficultyLevel` | string |  |
| `enableTestCase` | boolean |  |
| `format` | string |  |
| `hasCorrectAnswer` | boolean |  |
| `isMandatory` | boolean |  |
| `isPreviewQuestion` | boolean |  |
| `isScorableQuestion` | boolean |  |
| `language` | string |  |
| `maximumScore` | number |  |
| `modified` | string |  |
| `question` | string |  |
| `recordingTime` | number |  |
| `reviewerStatus` | string |  |
| `score` | number |  |
| `showTypingResultToCandidate` | boolean |  |
| `skill` | string |  |
| `skillId` | string |  |
| `source` | string |  |
| `sourceId` | number |  |
| `status` | string |  |
| `testLibraryId` | string |  |
| `testLibraryTitle` | string |  |
| `timeLimit` | number |  |
| `title` | string |  |

## Native endpoint

Through the native Testlify API, this operation is `GET /v1/question/:questionId` (base URL `https://api.testlify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-question.md) for the provider-specific parameters and requirements.

