# PiAPI/Qwen: Get Task

Retrieves task status details from PiAPI/Qwen.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIQwen/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Qwen `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIQwen/actions/get-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "task_id": "task-id"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIQwen/actions/get-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "task_id": "task-id"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `task_id` | string | yes | Example: `task-id`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "model": "string",
        "output": {
          "image_url": "https://example.com"
        },
        "status": "string",
        "task_id": "string",
        "task_type": "string"
      },
      "timestamp": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data.model` | string | Model used for the task. |
| `data.output.image_url` | string | Generated image URL when the task output is available. |
| `data.status` | string | Current PiAPI task status. |
| `data.task_id` | string | PiAPI task identifier. |
| `data.task_type` | string | PiAPI task type for the task. |
| `timestamp` | number | Unix timestamp for the task lookup response. |

## Native endpoint

Through the native PiAPI/Qwen API, this operation is `GET /task/{task_id}` (base URL `https://api.piapi.ai/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

