# CheckFlow: List Task Assignments



```
POST https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/list-task-assignments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CheckFlow `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/list-task-assignments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "assigneeId": "21831",
    "assigneeType": "1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/checkFlow/actions/list-task-assignments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "assigneeId": "21831",
      "assigneeType": "1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `assigneeId` | number | yes | The assignee ID to list assignments for. Example: `21831`. |
| `assigneeType` | number | yes | The assignee type. Use 1 for member and 2 for group. Example: `1`. |
| `includeTeamMemberGroups` | boolean | no | Whether to include tasks assigned via groups the member belongs to. Example: `true`. |
| `includeCompletedTasks` | boolean | no | Whether to include completed tasks in the results. Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "assignees": [
        {}
      ],
      "isAssignedExclusively": true,
      "taskId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `assignees` | array<object> |  |
| `isAssignedExclusively` | boolean |  |
| `taskId` | number |  |

## Native endpoint

Through the native CheckFlow API, this operation is `GET /api/task/assignments` (base URL `https://app.checkflow.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-task-assignments.md) for the provider-specific parameters and requirements.

