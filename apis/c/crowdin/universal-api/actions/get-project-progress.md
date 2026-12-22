# Crowdin: Get Project Progress

Retrieves project progress by language from Crowdin.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/get-project-progress/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crowdin `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/get-project-progress/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/get-project-progress/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1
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
| `projectId` | number | yes |  |
| `languageIds[]` | array<string> | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approvalProgress": 1,
      "language": {},
      "languageId": "string",
      "phrases": {},
      "qaChecksStatus": {},
      "translationProgress": 1,
      "words": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approvalProgress` | number |  |
| `language` | object |  |
| `languageId` | string |  |
| `phrases` | object |  |
| `qaChecksStatus` | object |  |
| `translationProgress` | number |  |
| `words` | object |  |

## Native endpoint

Through the native Crowdin API, this operation is `GET /projects/:projectId/languages/progress` (base URL `https://api.crowdin.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-project-progress.md) for the provider-specific parameters and requirements.

