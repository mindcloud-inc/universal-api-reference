# TickTick: Get Task

Retrieves a task from TickTick by project and task ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TickTick `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectId": "string",
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tickTick/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectId": "string",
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
| `projectId` | list<string> | yes | Project identifier |
| `taskId` | string | yes | Task identifier |

## Response

```json
{
  "success": true,
  "data": [
    {
      "completedTime": "string",
      "content": "string",
      "desc": "string",
      "dueDate": "string",
      "id": "string",
      "isAllDay": true,
      "items": [
        {}
      ],
      "kind": "string",
      "priority": 1,
      "projectId": "string",
      "reminders": [
        "string"
      ],
      "repeatFlag": "string",
      "sortOrder": 1,
      "startDate": "string",
      "status": 1,
      "timeZone": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `completedTime` | string |  |
| `content` | string |  |
| `desc` | string |  |
| `dueDate` | string |  |
| `id` | string |  |
| `isAllDay` | boolean |  |
| `items` | array<object> |  |
| `kind` | string |  |
| `priority` | number |  |
| `projectId` | string |  |
| `reminders` | array<string> |  |
| `repeatFlag` | string |  |
| `sortOrder` | number |  |
| `startDate` | string |  |
| `status` | number |  |
| `timeZone` | string |  |
| `title` | string |  |

## Native endpoint

Through the native TickTick API, this operation is `GET /open/v1/project/:projectId/task/:taskId` (base URL `https://api.ticktick.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

