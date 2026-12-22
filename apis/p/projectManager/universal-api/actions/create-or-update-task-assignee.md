# ProjectManager: Create Or Update TaskAssignee

Creates or updates task assignees in ProjectManager.

```
POST https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/create-or-update-task-assignee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProjectManager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/create-or-update-task-assignee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskId": "22222222-2222-2222-2222-222222222222",
    "value[]": "sample"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/projectManager/actions/create-or-update-task-assignee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskId": "22222222-2222-2222-2222-222222222222",
      "value[]": "sample",
      "value[]": "sample",
      "value[]": "sample",
      "value[]": "sample"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskId` | string | yes | The unique identifier of the Task to add or update an assignment Example: `22222222-2222-2222-2222-222222222222`. |
| `value[]` | array | yes | Example: `sample`. |
| `value[]` | array | yes | Example: `sample`. |
| `value[]` | array | yes | Example: `sample`. |
| `value[]` | array | yes | Example: `sample`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "changeSetId": "string",
      "id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changeSetId` | string |  |
| `id` | string |  |

## Native endpoint

Through the native ProjectManager API, this operation is `PUT /api/data/tasks/:taskId/assignees` (base URL `https://api.projectmanager.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-or-update-task-assignee.md) for the provider-specific parameters and requirements.

