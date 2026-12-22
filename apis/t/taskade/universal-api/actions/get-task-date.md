# Taskade: Get Task Date

Retrieves date details for a Taskade task.

```
POST https://connect.mindcloud.co/v2/universal/apps/taskade/actions/get-task-date/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Taskade `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskade/actions/get-task-date/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskade/actions/get-task-date/run', {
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
| `projectId` | string | yes | Project ID. |
| `taskId` | string | yes | Task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": {},
      "start": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | object | Task end date and time payload. |
| `start` | object | Task start date and time payload. |

## Native endpoint

Through the native Taskade API, this operation is `GET /projects/:projectId/tasks/:taskId/date` (base URL `https://www.taskade.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task-date.md) for the provider-specific parameters and requirements.

