# actiTIME: Get Task

Retrieves a specific task from actiTIME.

```
POST https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a actiTIME `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/actiTIME/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allowedActions": {
        "canDelete": true,
        "canModify": true
      },
      "created": "2026-05-07T12:00:00.000Z",
      "customerId": 1,
      "customerName": "Ava Chen",
      "deadline": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "estimatedTime": 1,
      "id": 1,
      "name": "Ava Chen",
      "projectId": 1,
      "projectName": "Ava Chen",
      "status": "string",
      "typeOfWorkId": 1,
      "typeOfWorkName": "Ava Chen",
      "url": "https://example.com",
      "workflowStatusId": 1,
      "workflowStatusName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowedActions.canDelete` | boolean | Whether the task can be deleted. |
| `allowedActions.canModify` | boolean | Whether the task can be modified. |
| `created` | date | Creation date and time. |
| `customerId` | number | Customer identifier. |
| `customerName` | string | Customer name. |
| `deadline` | date | Task deadline. |
| `description` | string | Task description. |
| `estimatedTime` | number | Estimated time in minutes. |
| `id` | number | Unique task identifier. |
| `name` | string | Task name. |
| `projectId` | number | Project identifier. |
| `projectName` | string | Project name. |
| `status` | string | Task status. |
| `typeOfWorkId` | number | Type of work identifier. |
| `typeOfWorkName` | string | Type of work name. |
| `url` | string | Task URL. |
| `workflowStatusId` | number | Workflow status identifier. |
| `workflowStatusName` | string | Workflow status name. |

## Native endpoint

Through the native actiTIME API, this operation is `GET /tasks/:id` (base URL `{{credentials.instanceUrl}}/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

