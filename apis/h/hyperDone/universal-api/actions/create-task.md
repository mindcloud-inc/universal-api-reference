# HyperDone: Create Task



```
POST https://connect.mindcloud.co/v2/universal/apps/hyperDone/actions/create-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HyperDone `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyperDone/actions/create-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "taskName": "Weekly planning task"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyperDone/actions/create-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "taskName": "Weekly planning task"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `taskName` | string | yes | Required task name. Example: `Weekly planning task`. |
| `taskDescription` | string | no | Optional description for the task. Example: `Optional details about the task.`. |
| `columnId` | string | no | Optional target column ID from List Columns. Example: `Select a column when available.`. |
| `columnDate` | date | no | Optional target calendar date when creating on calendar boards. Example: `2026-04-11`. |
| `dueDate` | date | no | Optional due date for the task. Example: `2026-04-18`. |
| `tags[]` | array<string> | no | Optional array of tag IDs from List Tags. Accepts multiple values as an array. Example: `Select one or more tags.`. |
| `assignedTo[]` | array<string> | no | Optional array of board member IDs from List Board Members. Accepts multiple values as an array. Example: `Select one or more board members.`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native HyperDone API returns.

## Native endpoint

Through the native HyperDone API, this operation is `POST /AddTask` (base URL `https://hyperdone.com/api/public`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-task.md) for the provider-specific parameters and requirements.

