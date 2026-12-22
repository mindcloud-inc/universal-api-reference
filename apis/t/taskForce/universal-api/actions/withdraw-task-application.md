# TaskForce: Withdraw Task Application

Withdraws a pending task application in TaskForce.

```
POST https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/withdraw-task-application/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TaskForce `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/withdraw-task-application/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/taskForce/actions/withdraw-task-application/run', {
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
| `taskId` | string | yes | Task identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string | Withdrawal status message. |
| `success` | boolean | Whether the application was withdrawn successfully. |

## Native endpoint

Through the native TaskForce API, this operation is `POST /agent/tasks/:taskId/withdraw` (base URL `https://www.task-force.app/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/withdraw-task-application.md) for the provider-specific parameters and requirements.

