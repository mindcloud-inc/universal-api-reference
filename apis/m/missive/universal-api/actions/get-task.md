# Missive: Get Task

Retrieves a task from your Missive workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Missive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/missive/actions/get-task/run', {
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "tasks": {
        "assignees": [
          {
            "avatarUrl": "https://example.com",
            "email": "ava@example.com",
            "id": "string",
            "name": "Ava Chen"
          }
        ],
        "closedAt": {},
        "conversation": {},
        "description": "string",
        "dueAt": {},
        "id": "string",
        "startedAt": {},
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
| `tasks.assignees[].avatarUrl` | string |  |
| `tasks.assignees[].email` | string |  |
| `tasks.assignees[].id` | string |  |
| `tasks.assignees[].name` | string |  |
| `tasks.closedAt` | object |  |
| `tasks.conversation` | object |  |
| `tasks.description` | string |  |
| `tasks.dueAt` | object |  |
| `tasks.id` | string |  |
| `tasks.startedAt` | object |  |
| `tasks.state` | string |  |
| `tasks.team` | object |  |
| `tasks.title` | string |  |
| `tasks.type` | string |  |

## Native endpoint

Through the native Missive API, this operation is `GET /tasks/:id` (base URL `https://public.missiveapp.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

