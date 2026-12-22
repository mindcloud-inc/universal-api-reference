# Pachca (Admin): Create Task

Creates a new task in the Pachca Admin API.

```
POST https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/create-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pachca (Admin) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/create-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task.kind": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/create-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task.kind": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task.kind` | string | yes | Task type. Valid values: call, meeting, reminder, event, email. |
| `task.content` | string | no |  |
| `task.dueAt` | date | no |  |
| `task.priority` | number | no |  |
| `task.performerIds[]` | array<number> | no |  |
| `task.chatId` | number | no |  |
| `task.allDay` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "allDay": true,
        "chatId": 1,
        "content": "string",
        "createdAt": "string",
        "dueAt": {},
        "id": 1,
        "kind": "string",
        "performerIds": [
          1
        ],
        "priority": 1,
        "status": "string",
        "userId": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.allDay` | boolean |  |
| `data.chatId` | number |  |
| `data.content` | string |  |
| `data.createdAt` | string |  |
| `data.dueAt` | object |  |
| `data.id` | number |  |
| `data.kind` | string |  |
| `data.performerIds[]` | number |  |
| `data.priority` | number |  |
| `data.status` | string |  |
| `data.userId` | number |  |

## Native endpoint

Through the native Pachca (Admin) API, this operation is `POST /tasks` (base URL `https://api.pachca.com/api/shared/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-task.md) for the provider-specific parameters and requirements.

