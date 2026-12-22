# Taskade: Move Task

Moves a task within a Taskade project.

```
POST https://connect.mindcloud.co/v2/universal/apps/taskade/actions/move-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Taskade `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskade/actions/move-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "taskId": "string",
    "target.taskId": "string",
    "target.position": "beforebegin"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskade/actions/move-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "taskId": "string",
      "target.taskId": "string",
      "target.position": "beforebegin"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | yes | Project ID. |
| `taskId` | string | yes | Task ID. |
| `target.taskId` | string | yes | Target task ID. |
| `target.position` | string | yes | Relative insertion position. Default: `beforebegin`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completed": true,
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completed` | boolean | Whether the task is completed. |
| `id` | string | Task ID. |

## Native endpoint

Through the native Taskade API, this operation is `PUT /projects/:projectId/tasks/:taskId/move` (base URL `https://www.taskade.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/move-task.md) for the provider-specific parameters and requirements.

