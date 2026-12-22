# Chatwork: Update Chat Task Completion Status



```
POST https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/update-chat-task-completion-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Chatwork `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/update-chat-task-completion-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "roomId": "123456789",
    "taskId": "123456789",
    "status": "done"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chatwork/actions/update-chat-task-completion-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "roomId": "123456789",
      "taskId": "123456789",
      "status": "done"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `roomId` | number | yes | Room ID. Example: `123456789`. |
| `taskId` | number | yes | Task ID. Example: `123456789`. |
| `status` | list<string> | yes | Task status value. Use open to reopen a task or done to complete it. One of: `done`, `open`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `taskId` | string |  |

## Native endpoint

Through the native Chatwork API, this operation is `PUT /rooms/:room_id/tasks/:task_id/status` (base URL `https://api.chatwork.com/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-chat-task-completion-status.md) for the provider-specific parameters and requirements.

