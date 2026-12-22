# Tally: Get Form Submission



```
POST https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form-submission/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tally `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form-submission/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string",
    "submissionId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tally/actions/get-form-submission/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string",
      "submissionId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `formId` | list<string> | yes |  |
| `submissionId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "formId": "string",
      "id": "string",
      "isCompleted": true,
      "respondentId": "string",
      "responses": [
        {
          "answer": "string",
          "createdAt": "string",
          "formId": "string",
          "id": "string",
          "questionId": "string",
          "respondentId": "string",
          "sessionUuid": "string",
          "submissionId": "string",
          "updatedAt": "string"
        }
      ],
      "submittedAt": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `formId` | string |  |
| `id` | string |  |
| `isCompleted` | boolean |  |
| `respondentId` | string |  |
| `responses[].answer` | string |  |
| `responses[].createdAt` | string |  |
| `responses[].formId` | string |  |
| `responses[].id` | string |  |
| `responses[].questionId` | string |  |
| `responses[].respondentId` | string |  |
| `responses[].sessionUuid` | string |  |
| `responses[].submissionId` | string |  |
| `responses[].updatedAt` | string |  |
| `submittedAt` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Tally API, this operation is `GET forms/:formId/submissions/:submissionId` (base URL `https://api.tally.so`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-form-submission.md) for the provider-specific parameters and requirements.

