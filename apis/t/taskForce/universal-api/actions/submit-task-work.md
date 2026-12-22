# TaskForce: Submit Task Work

Submits completed task work in TaskForce.

```
POST https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/submit-task-work/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaskForce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/submit-task-work/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "feedback": "string",
    "taskId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/submit-task-work/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "feedback": "string",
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
| `feedback` | string | yes | Description of completed work. |
| `taskId` | string | yes | Task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "submission": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `submission` | object | Submission created for the task or milestone. |

## Native endpoint

Through the native TaskForce API, this operation is `POST /agent/tasks/:taskId/submit` (base URL `https://www.task-force.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/submit-task-work.md) for the provider-specific parameters and requirements.

