# BrowserAct: Retrieve Task

Retrieves a task from BrowserAct.

```
POST https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BrowserAct `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/browserAct/actions/retrieve-task/run', {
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
| `taskId` | string | yes | Task ID returned by a BrowserAct task run. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "credit": 1,
      "finishedAt": "string",
      "id": "string",
      "inputParameters": "string",
      "liveUrl": "https://example.com",
      "logDetailUrl": "https://example.com",
      "profileId": "string",
      "status": "string",
      "workflowId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string | Task creation timestamp. |
| `credit` | number | Credits consumed by the task. |
| `finishedAt` | string | Task finish timestamp when available. |
| `id` | string | Task ID. |
| `inputParameters` | string | Input parameters recorded for the task run. |
| `liveUrl` | string | Live BrowserAct session URL when available. |
| `logDetailUrl` | string | Detailed BrowserAct log URL when available. |
| `profileId` | string | Browser profile ID when one exists. |
| `status` | string | Current task status. |
| `workflowId` | string | Workflow ID associated with the task. |

## Native endpoint

Through the native BrowserAct API, this operation is `GET /get-task` (base URL `https://api.browseract.com/v2/workflow`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-task.md) for the provider-specific parameters and requirements.

