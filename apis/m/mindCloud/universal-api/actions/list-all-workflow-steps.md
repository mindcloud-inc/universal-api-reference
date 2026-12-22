# MindCloud: List All Workflow Steps



```
POST https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-all-workflow-steps/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MindCloud `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-all-workflow-steps/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mindCloud/actions/list-all-workflow-steps/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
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
| `workflowId` | list<string> | no | Only steps of this workflow. Example: `Wq3kZ8pLx2Nb`. |
| `isTrigger` | boolean | no | True for triggers only, false for steps only. |
| `operation` | list<string> | no | Only steps whose action does this to records in its app. One of: `create`, `delete`, `read`, `update`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `appSlug` | string | no | Only steps that run this app or built-in type. Example: `hubspot`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "actionId": "string",
      "actionName": "Ava Chen",
      "appName": "Ava Chen",
      "appSlug": "string",
      "createdOn": "2026-05-07T12:00:00.000Z",
      "functionId": "string",
      "id": "string",
      "isConfigured": true,
      "isDisabled": true,
      "isTrigger": true,
      "name": "Ava Chen",
      "operation": "string",
      "updatedOn": "2026-05-07T12:00:00.000Z",
      "workflowId": "string",
      "workflowName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `actionId` | string | The app action the step runs, or the app event a trigger listens for. |
| `actionName` | string | The action's display name. |
| `appName` | string | The app's display name. Empty for a built-in type. |
| `appSlug` | string | The app the step runs, or the built-in type, like iterate or schedule. |
| `createdOn` | date | When the step was added. |
| `functionId` | string | The function the step calls, if any. |
| `id` | string | The step's id, stable across edits. |
| `isConfigured` | boolean | True when every required setting of the step is filled in. |
| `isDisabled` | boolean | True when the step is turned off and skipped. |
| `isTrigger` | boolean | True for a trigger, which starts the workflow. A schedule trigger's name says when it runs. |
| `name` | string | The step's name. |
| `operation` | string | What the step's action does to records in its app: read, create, update or delete. Empty for a trigger, a built-in type, and an action that does not say. |
| `updatedOn` | date | When the step was last changed. |
| `workflowId` | string | The workflow the step belongs to. |
| `workflowName` | string | The workflow's current name. |

## Native endpoint

Through the native MindCloud API, this operation is `GET /v2/workflow-steps` (base URL `https://connect.mindcloud.co`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-all-workflow-steps.md) for the provider-specific parameters and requirements.

