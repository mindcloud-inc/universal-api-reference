# Missive: Update Task

Updates a task in your Missive workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/update-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/update-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/update-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | Task ID. |
| `title` | string | no | Task title. Max 1000 characters. |
| `description` | string | no | Task description. Max 10000 characters. |
| `state` | list | no | Task state. One of: `closed`, `in_progress`, `todo`. |
| `assignees[]` | array<string> | no | Array of user ID strings. |
| `team` | string | no | Team ID string. |
| `dueAt` | date | no | Unix timestamp for task due date. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "tasks": {
        "assignees": [
          "string"
        ],
        "closedAt": {},
        "conversation": {},
        "description": "string",
        "dueAt": {},
        "id": "string",
        "startedAt": 1,
        "state": "string",
        "team": {},
        "title": "string",
        "type": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `tasks.assignees[]` | string |  |
| `tasks.closedAt` | object |  |
| `tasks.conversation` | object |  |
| `tasks.description` | string |  |
| `tasks.dueAt` | object |  |
| `tasks.id` | string |  |
| `tasks.startedAt` | number |  |
| `tasks.state` | string |  |
| `tasks.team` | object |  |
| `tasks.title` | string |  |
| `tasks.type` | string |  |

## Native endpoint

Through the native Missive API, this operation is `PATCH /tasks/:id` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task.md) for the provider-specific parameters and requirements.

