# KanbanFlow: Get tasks by column

Retrieves tasks from a KanbanFlow column.

```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-tasks-by-column/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a KanbanFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-tasks-by-column/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "columnId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanFlow/actions/get-tasks-by-column/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "columnId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `columnId` | string | yes | The KanbanFlow column ID to list tasks from. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "columnId": "string",
      "columnName": "Ava Chen",
      "tasks": [
        {
          "collaborators": [
            {
              "userId": "string"
            }
          ],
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
      "tasksLimited": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `columnId` | string |  |
| `columnName` | string |  |
| `tasks` | array<object> |  |
| `tasks[].collaborators` | array<object> |  |
| `tasks[].collaborators[].userId` | string |  |
| `tasks[].color` | string |  |
| `tasks[].columnId` | string |  |
| `tasks[].description` | string |  |
| `tasks[].labels` | array<object> |  |
| `tasks[].labels[].name` | string |  |
| `tasks[].labels[].pinned` | boolean |  |
| `tasks[].name` | string |  |
| `tasks[].subTasks` | array<object> |  |
| `tasks[].subTasks[].finished` | boolean |  |
| `tasks[].subTasks[].name` | string |  |
| `tasks[].totalSecondsEstimate` | number |  |
| `tasks[].totalSecondsSpent` | number |  |
| `tasksLimited` | boolean |  |

## Native endpoint

Through the native KanbanFlow API, this operation is `GET /tasks` (base URL `https://kanbanflow.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tasks-by-column.md) for the provider-specific parameters and requirements.

