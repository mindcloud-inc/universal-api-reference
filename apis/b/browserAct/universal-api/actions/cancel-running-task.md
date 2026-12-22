# BrowserAct: Cancel Running Task

Updates a running task in BrowserAct to cancel execution.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/cancel-running-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/cancel-running-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/cancel-running-task/run', {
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
| `taskId` | string | yes | The BrowserAct task ID to cancel. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bizCode` | number | no | Optional business cancellation code for your own tracking. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BrowserAct API returns.

## Native endpoint

Through the native BrowserAct API, this operation is `PUT /stop-task` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/cancel-running-task.md) for the provider-specific parameters and requirements.

