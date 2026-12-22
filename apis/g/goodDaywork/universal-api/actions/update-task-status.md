# GoodDay.work: Update Task Status

Updates the status of a GoodDay.work task.

```
POST https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/update-task-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GoodDay.work `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/update-task-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string",
    "userId": "string",
    "statusId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/goodDaywork/actions/update-task-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "string",
      "userId": "string",
      "statusId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | GoodDay task ID. |
| `userId` | string | yes | User on behalf of whom status update is executed. |
| `statusId` | string | yes | New status ID. |
| `message` | string | no | Optional status comment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignedToUserId": "string",
      "createdByUserId": "string",
      "id": "string",
      "projectId": "string",
      "taskStatusId": "string",
      "title": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignedToUserId` | string | Assigned user ID. |
| `createdByUserId` | string | User who created the task. |
| `id` | string | Task ID. |
| `projectId` | string | Associated project ID. |
| `taskStatusId` | string | Task status ID. |
| `title` | string | Task title. |

## Native endpoint

Through the native GoodDay.work API, this operation is `PUT /task/:taskId/status` (base URL `https://api.goodday.work/2.0`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-task-status.md) for the provider-specific parameters and requirements.

