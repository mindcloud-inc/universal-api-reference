# Document AI: Answer Document Questions



```
POST https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/answer-document-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/answer-document-questions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "InputFile": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/documentAI/actions/answer-document-questions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "InputFile": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `InputFile` | string | yes | Base64-encoded document content to answer questions from. |
| `QuestionsYesNo[]` | array<object> | no | Yes/no questions to answer from the document. |
| `QuestionsMultipleChoice[]` | array<object> | no | Multiple-choice questions to answer from the document. |
| `QuestionsFreeResponse[]` | array<object> | no | Free-response questions to answer from the document. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `RecognitionMode` | string | no | OCR recognition mode. Default: `Advanced`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "answerResults": [
        {}
      ],
      "confidenceScore": 1,
      "successful": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `answerResults` | array<object> | Answers extracted from the document. |
| `confidenceScore` | number | Overall confidence score. |
| `successful` | boolean | Whether the question answering request succeeded. |

## Native endpoint

Through the native Document AI API, this operation is `POST /document-ai/document/analyze/answer-questions` (base URL `https://api.cloudmersive.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/answer-document-questions.md) for the provider-specific parameters and requirements.

