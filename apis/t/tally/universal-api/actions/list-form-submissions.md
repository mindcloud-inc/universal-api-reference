# Tally: List Form Submissions



```
POST https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-submissions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tally `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-submissions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "formId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tally/actions/list-form-submissions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "formId": "string"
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
| `formId` | list<string> | yes |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filter` | list<string> | no | Filter submissions by status |
| `startDate` | date | no | Filter submissions submitted on or after this date |
| `endDate` | date | no | Filter submissions submitted on or before this date |
| `afterId` | string | no | Get submissions that came after a specific submission ID |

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

Through the native Tally API, this operation is `GET forms/:formId/submissions` (base URL `https://api.tally.so`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-form-submissions.md) for the provider-specific parameters and requirements.

