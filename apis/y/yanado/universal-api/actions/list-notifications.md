# Yanado: List Notifications

Retrieves notifications from Yanado by type.

```
POST https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-notifications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yanado `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-notifications/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-notifications/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `type` | string | yes | Notification type from the Yanado path parameter. |
| `anyUser` | boolean | no | Return notifications for any user. |
| `listId` | string | no | Limit notifications to one list. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigneeId": "string",
      "assigneeName": "Ava Chen",
      "created": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "listId": "string",
      "listName": "Ava Chen",
      "statusId": "string",
      "statusName": "Ava Chen",
      "taskCreated": "2026-05-07T12:00:00.000Z",
      "taskDescription": "string",
      "taskDueDate": "2026-05-07T12:00:00.000Z",
      "taskHighPriority": true,
      "taskId": "string",
      "taskName": "Ava Chen",
      "userId": "string",
      "userName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assigneeId` | string | Assignee ID |
| `assigneeName` | string | Assignee name |
| `created` | date | Notification creation time |
| `id` | number | Notification ID |
| `listId` | string | List ID |
| `listName` | string | List name |
| `statusId` | string | Status ID |
| `statusName` | string | Status name |
| `taskCreated` | date | Task creation time |
| `taskDescription` | string | Task description |
| `taskDueDate` | date | Task due date |
| `taskHighPriority` | boolean | Whether the task is high priority |
| `taskId` | string | Task ID |
| `taskName` | string | Task name |
| `userId` | string | User ID |
| `userName` | string | User name |

## Native endpoint

Through the native Yanado API, this operation is `GET /public-api/notifications/:type` (base URL `https://api.yanado.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-notifications.md) for the provider-specific parameters and requirements.

