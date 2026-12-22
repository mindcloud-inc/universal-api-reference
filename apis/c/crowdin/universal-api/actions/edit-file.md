# Crowdin: Edit File

Updates an existing file in a Crowdin project.

```
POST https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/edit-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Crowdin `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/edit-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": 1,
    "fileId": 1,
    "operations[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/crowdin/actions/edit-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": 1,
      "fileId": 1,
      "operations[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | number | yes |  |
| `fileId` | number | yes |  |
| `operations[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "branchId": 1,
      "context": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "directoryId": 1,
      "excludedTargetLanguages": [
        "string"
      ],
      "exportOptions": {},
      "id": 1,
      "importOptions": {},
      "name": "Ava Chen",
      "parserVersion": 1,
      "path": "string",
      "priority": "string",
      "projectId": 1,
      "revisionId": 1,
      "status": "string",
      "title": "string",
      "type": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `branchId` | number |  |
| `context` | string |  |
| `createdAt` | date |  |
| `directoryId` | number |  |
| `excludedTargetLanguages` | array<string> |  |
| `exportOptions` | object |  |
| `id` | number |  |
| `importOptions` | object |  |
| `name` | string |  |
| `parserVersion` | number |  |
| `path` | string |  |
| `priority` | string |  |
| `projectId` | number |  |
| `revisionId` | number |  |
| `status` | string |  |
| `title` | string |  |
| `type` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Crowdin API, this operation is `PATCH /projects/:projectId/files/:fileId` (base URL `https://api.crowdin.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/edit-file.md) for the provider-specific parameters and requirements.

