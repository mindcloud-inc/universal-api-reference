# zipBoard: Create Task

Creates a new task in zipBoard.

```
POST https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/create-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a zipBoard `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/create-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "title": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zipBoard/actions/create-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
      "title": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `description` | string | no | Optional task description. |
| `priority` | string | no | Optional task priority. |
| `projectId` | string | yes | Project ID where the task should be created. |
| `status` | string | no | Optional task status. |
| `title` | string | yes | Task title. |
| `type` | string | no | Optional task type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentId": "string",
      "commentText": "string",
      "commentType": "string",
      "project_id": "string",
      "taskId": "string",
      "taskPriority": "string",
      "taskStatus": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentId` | string | Comment identifier. |
| `commentText` | string | Task text. |
| `commentType` | string | Comment type. |
| `project_id` | string | Project identifier. |
| `taskId` | string | Task identifier. |
| `taskPriority` | string | Task priority. |
| `taskStatus` | string | Task status. |

## Native endpoint

Through the native zipBoard API, this operation is `POST /issues/tasks` (base URL `https://app.zipboard.co/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-task.md) for the provider-specific parameters and requirements.

