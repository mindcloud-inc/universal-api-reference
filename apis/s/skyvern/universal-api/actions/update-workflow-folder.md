# Skyvern: Update Workflow Folder

Updates a workflow's folder assignment in Skyvern.

```
POST https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/update-workflow-folder/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Skyvern `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/update-workflow-folder/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "workflowPermanentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/skyvern/actions/update-workflow-folder/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "workflowPermanentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `folderId` | string | no | Folder ID to assign workflow to. Set to null to remove from folder. |
| `workflowPermanentId` | string | yes | Workflow permanent ID |

## Response

```json
{
  "success": true,
  "data": [
    {
      "adaptiveCaching": true,
      "aiFallback": true,
      "cacheKey": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "extraHttpHeaders": {},
      "folderId": "string",
      "generateScriptOnTerminal": true,
      "importError": "string",
      "isSavedTask": true,
      "isTemplate": true,
      "maxScreenshotScrolls": 1,
      "model": {},
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "organizationId": "string",
      "persistBrowserSession": true,
      "proxyLocation": {},
      "runSequentially": true,
      "runWith": "string",
      "sequentialKey": "string",
      "status": "string",
      "title": "string",
      "totpIdentifier": "string",
      "totpVerificationUrl": "https://example.com",
      "version": 1,
      "webhookCallbackUrl": "https://example.com",
      "workflowDefinition": {},
      "workflowId": "string",
      "workflowPermanentId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `adaptiveCaching` | boolean | Whether adaptive caching is enabled |
| `aiFallback` | boolean | Whether the workflow can fall back to AI |
| `cacheKey` | string | Workflow cache key |
| `createdAt` | date | Workflow creation timestamp |
| `deletedAt` | date | Workflow deletion timestamp |
| `description` | string | Workflow description |
| `extraHttpHeaders` | object | Additional HTTP headers used by the workflow |
| `folderId` | string | Folder ID |
| `generateScriptOnTerminal` | boolean | Whether to generate script output on the terminal |
| `importError` | string | Import error message, when present |
| `isSavedTask` | boolean | Whether this workflow is saved as a task |
| `isTemplate` | boolean | Whether this workflow is a template |
| `maxScreenshotScrolls` | number | Maximum number of screenshot scrolls |
| `model` | object | Model configuration |
| `modifiedAt` | date | Workflow last modification timestamp |
| `organizationId` | string | Organization ID |
| `persistBrowserSession` | boolean | Whether the browser session is persisted |
| `proxyLocation` | object | Proxy location configuration |
| `runSequentially` | boolean | Whether workflow runs are forced to be sequential |
| `runWith` | string | Execution mode used for this workflow |
| `sequentialKey` | string | Sequential execution key |
| `status` | string | Workflow status |
| `title` | string | Workflow title |
| `totpIdentifier` | string | TOTP identifier |
| `totpVerificationUrl` | string | TOTP verification URL |
| `version` | number | Workflow version |
| `webhookCallbackUrl` | string | Webhook callback URL |
| `workflowDefinition` | object | Workflow definition payload |
| `workflowId` | string | Workflow ID |
| `workflowPermanentId` | string | Permanent workflow identifier |

## Native endpoint

Through the native Skyvern API, this operation is `PUT /v1/workflows/:workflow_permanent_id/folder` (base URL `https://api.skyvern.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-workflow-folder.md) for the provider-specific parameters and requirements.

