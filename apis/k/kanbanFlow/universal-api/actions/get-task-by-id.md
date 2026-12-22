# KanbanFlow: Get task by ID

Retrieves a task from KanbanFlow by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-task-by-id/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KanbanFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-task-by-id/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-task-by-id/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The KanbanFlow task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "color": "string",
      "columnId": "string",
      "description": "string",
      "labels": [
        {
          "name": "Ava Chen",
          "pinned": true
        }
      ],
      "name": "Ava Chen",
      "subTasks": [
        {
          "finished": true,
          "name": "Ava Chen"
        }
      ],
      "totalSecondsEstimate": 1,
      "totalSecondsSpent": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `color` | string |  |
| `columnId` | string |  |
| `description` | string |  |
| `labels` | array<object> |  |
| `labels[].name` | string |  |
| `labels[].pinned` | boolean |  |
| `name` | string |  |
| `subTasks` | array<object> |  |
| `subTasks[].finished` | boolean |  |
| `subTasks[].name` | string |  |
| `totalSecondsEstimate` | number |  |
| `totalSecondsSpent` | number |  |

## Native endpoint

Through the native KanbanFlow API, this operation is `GET /tasks/:taskId` (base URL `https://kanbanflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-by-id.md) for the provider-specific parameters and requirements.

