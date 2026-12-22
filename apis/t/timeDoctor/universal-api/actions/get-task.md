# Time Doctor: Get Task

Retrieves a task from Time Doctor.

```
POST https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Time Doctor `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/timeDoctor/actions/get-task/run', {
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
| `taskId` | string | yes | ID of the task to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deleted": true,
      "deletedAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "id": "string",
      "integration": {},
      "name": "Ava Chen",
      "project": {},
      "reporterId": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deleted` | boolean |  |
| `deletedAt` | date |  |
| `description` | string |  |
| `id` | string |  |
| `integration` | object |  |
| `name` | string |  |
| `project` | object |  |
| `reporterId` | string |  |
| `status` | string |  |

## Native endpoint

Through the native Time Doctor API, this operation is `GET /api/1.0/tasks/:taskId` (base URL `https://api2.timedoctor.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

