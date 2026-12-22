# SuperOps IT: Get Task



```
POST https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SuperOps IT `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/superOpsIT/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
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
| `taskId` | string | yes | The SuperOps task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "getTask": {
        "actualEndDate": "2026-05-07T12:00:00.000Z",
        "actualStartDate": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "displayId": "string",
        "estimatedTime": 1,
        "overdue": true,
        "status": "string",
        "taskId": "string",
        "taskOrder": 1,
        "techGroup": {
          "groupId": "string",
          "name": "Ava Chen"
        },
        "technician": {
          "name": "Ava Chen",
          "userId": "string"
        },
        "title": "string",
        "workItem": {
          "displayId": "string",
          "module": "string",
          "workId": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `getTask.actualEndDate` | date |  |
| `getTask.actualStartDate` | date |  |
| `getTask.description` | string |  |
| `getTask.displayId` | string |  |
| `getTask.estimatedTime` | number |  |
| `getTask.overdue` | boolean |  |
| `getTask.status` | string |  |
| `getTask.taskId` | string |  |
| `getTask.taskOrder` | number |  |
| `getTask.techGroup.groupId` | string |  |
| `getTask.techGroup.name` | string |  |
| `getTask.technician.name` | string |  |
| `getTask.technician.userId` | string |  |
| `getTask.title` | string |  |
| `getTask.workItem.displayId` | string |  |
| `getTask.workItem.module` | string |  |
| `getTask.workItem.workId` | string |  |

## Native endpoint

Through the native SuperOps IT API, this operation is `POST /it` (base URL `https://api.superops.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

