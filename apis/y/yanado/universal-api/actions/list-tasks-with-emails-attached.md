# Yanado: List Tasks With Emails Attached

Retrieves tasks with attached emails from Yanado.

```
POST https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-tasks-with-emails-attached/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Yanado `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-tasks-with-emails-attached/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/yanado/actions/list-tasks-with-emails-attached/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `listId` | string | no | Filter tasks by list ID. |
| `assignee` | string | no | Filter tasks by assignee. |
| `statusId` | string | no | Filter tasks by status ID. |
| `query` | string | no | Search tasks by query text. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assigneeId": "string",
      "assigneeName": "Ava Chen",
      "id": 1,
      "listId": "string",
      "listName": "Ava Chen",
      "participantEmail": "ava@example.com",
      "participantName": "Ava Chen",
      "statusId": "string",
      "statusName": "Ava Chen",
      "subject": "string",
      "taskCreated": "2026-05-07T12:00:00.000Z",
      "taskDescription": "string",
      "taskDueDate": "2026-05-07T12:00:00.000Z",
      "taskHighPriority": true,
      "taskId": "string",
      "taskName": "Ava Chen",
      "threadId": "string"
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
| `id` | number | Email task ID |
| `listId` | string | List ID |
| `listName` | string | List name |
| `participantEmail` | string | Participant email |
| `participantName` | string | Participant name |
| `statusId` | string | Status ID |
| `statusName` | string | Status name |
| `subject` | string | Email subject |
| `taskCreated` | date | Task creation time |
| `taskDescription` | string | Task description |
| `taskDueDate` | date | Task due date |
| `taskHighPriority` | boolean | Whether the task is high priority |
| `taskId` | string | Task ID |
| `taskName` | string | Task name |
| `threadId` | string | Thread ID |

## Native endpoint

Through the native Yanado API, this operation is `GET /public-api/email-tasks` (base URL `https://api.yanado.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tasks-with-emails-attached.md) for the provider-specific parameters and requirements.

