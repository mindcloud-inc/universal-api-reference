# PiAPI/Luma (unofficial): Get Luma Task

Retrieves a Luma task from PiAPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-luma-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Luma (unofficial) `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-luma-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPILumaUnofficial/actions/get-luma-task/run', {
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
| `taskId` | string | yes | Luma task identifier returned by Create Luma Task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "code": 1,
      "data": {
        "config": {},
        "detail": {},
        "error": {},
        "input": {},
        "logs": [
          "string"
        ],
        "meta": {},
        "model": "string",
        "output": {
          "video": "string"
        },
        "status": "string",
        "task_id": "string",
        "task_type": "string"
      },
      "message": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `code` | number | PiAPI status code. |
| `data` | object | Task payload for the requested task_id. |
| `data.config` | object | Task configuration. |
| `data.detail` | object | Provider detail payload when present. |
| `data.error` | object | Provider error payload when the task fails. |
| `data.input` | object | Submitted generation input. |
| `data.logs` | array<string> | Provider log messages. |
| `data.meta` | object | Provider metadata including timestamps and usage. |
| `data.model` | string | Provider model family. |
| `data.output` | object | Generated output when available. |
| `data.output.video` | string | Generated video URL when the task is completed. |
| `data.status` | string | Current task status. |
| `data.task_id` | string | PiAPI task identifier. |
| `data.task_type` | string | PiAPI task type. |
| `message` | string | PiAPI status message. |

## Native endpoint

Through the native PiAPI/Luma (unofficial) API, this operation is `GET /api/v1/task/:task_id` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-luma-task.md) for the provider-specific parameters and requirements.

