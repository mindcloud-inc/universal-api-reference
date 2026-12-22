# Smartcat: Add Project Document

Adds a document to a Smartcat project.

```
POST https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/add-project-document/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Smartcat `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/add-project-document/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "project-id",
    "request": "[object Object],[object Object]",
    "FILE_1": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/smartcat/actions/add-project-document/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "project-id",
      "request": "[object Object],[object Object]",
      "FILE_1": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Target Smartcat project ID Example: `project-id`. |
| `request` | string<object> | yes | JSON array with one object per uploaded file, in the same order as the FILE parts. Example: `[object Object],[object Object]`. |
| `FILE_1` | file | yes |  |
| `FILE_2` | file | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "creationDate": "2026-05-07T12:00:00.000Z",
      "deadline": "2026-05-07T12:00:00.000Z",
      "documentDisassemblingStatus": "string",
      "externalId": "string",
      "filename": "Ava Chen",
      "fullPath": "string",
      "id": "string",
      "name": "Ava Chen",
      "placeholdersAreEnabled": true,
      "pretranslateCompleted": true,
      "projectId": "string",
      "readyForCompletion": true,
      "revisionLabel": "string",
      "sourceLanguage": "string",
      "status": "string",
      "targetLanguage": "string",
      "wordsCount": 1,
      "workflowStages": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `creationDate` | date | Document creation timestamp |
| `deadline` | date | Document deadline |
| `documentDisassemblingStatus` | string | Document disassembling status |
| `externalId` | string | External document identifier |
| `filename` | string | Stored filename |
| `fullPath` | string | Document full path |
| `id` | string | Document ID |
| `name` | string | Document display name |
| `placeholdersAreEnabled` | boolean | Whether placeholders are enabled |
| `pretranslateCompleted` | boolean | Whether pretranslation has completed |
| `projectId` | string | Parent project ID |
| `readyForCompletion` | boolean | Whether the document is ready for completion |
| `revisionLabel` | string | Smartcat revision label |
| `sourceLanguage` | string | Source language code |
| `status` | string | Document status |
| `targetLanguage` | string | Target language code |
| `wordsCount` | number | Document word count |
| `workflowStages` | array<object> | Workflow stages for the document |

## Native endpoint

Through the native Smartcat API, this operation is `POST /api/integration/v1/project/document` (base URL `https://smartcat.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-project-document.md) for the provider-specific parameters and requirements.

