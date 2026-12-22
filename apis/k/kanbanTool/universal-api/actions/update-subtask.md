# Kanban Tool: Update Subtask



```
POST https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/update-subtask/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kanban Tool `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/update-subtask/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "subtaskId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kanbanTool/actions/update-subtask/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "subtaskId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `subtaskId` | number | yes | Kanban Tool subtask ID. |
| `name` | string | no | Subtask title. Example: `Buy bread.`. |
| `assignedUserId` | number | no | User who should own the subtask. Example: `1000`. |
| `isCompleted` | boolean | no | Mark the subtask as completed. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | number | no | Move the subtask to another task. Example: `500000`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigned_user_id": 1,
      "created_at": "2026-05-07T12:00:00.000Z",
      "created_by_id": 1,
      "deleted_at": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "is_completed": true,
      "name": "Ava Chen",
      "position": 1,
      "task_id": 1,
      "updated_at": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigned_user_id` | number |  |
| `created_at` | date |  |
| `created_by_id` | number |  |
| `deleted_at` | date |  |
| `id` | number |  |
| `is_completed` | boolean |  |
| `name` | string |  |
| `position` | number |  |
| `task_id` | number |  |
| `updated_at` | date |  |

## Native endpoint

Through the native Kanban Tool API, this operation is `PATCH /subtasks/:subtask_id.json` (base URL `https://{{credentials.domain}}.kanbantool.com/api/v3`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-subtask.md) for the provider-specific parameters and requirements.

