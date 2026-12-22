# PiAPI/DiffRhythm: Get Task

Retrieves a DiffRhythm task from PiAPI/DiffRhythm.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/get-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/DiffRhythm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/get-task/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/get-task/run', {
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
| `taskId` | string | yes | The PiAPI task ID returned when you created the DiffRhythm generation task. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {
        "serviceMode": "string",
        "webhookConfig": {
          "endpoint": "string",
          "secret": "string"
        }
      },
      "detail": {},
      "error": {
        "code": 1,
        "detail": {},
        "message": "string",
        "rawMessage": "string"
      },
      "input": {
        "lyrics": "string",
        "styleAudio": "string",
        "stylePrompt": "string"
      },
      "logs": [
        {}
      ],
      "meta": {
        "createdAt": "string",
        "endedAt": "string",
        "isUsingPrivatePool": true,
        "startedAt": "string",
        "usage": {
          "consume": 1,
          "frozen": 1,
          "type": "string"
        }
      },
      "model": "string",
      "output": {},
      "status": "string",
      "taskId": "string",
      "taskType": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config.serviceMode` | string |  |
| `config.webhookConfig.endpoint` | string |  |
| `config.webhookConfig.secret` | string |  |
| `detail` | object |  |
| `error.code` | number |  |
| `error.detail` | object |  |
| `error.message` | string |  |
| `error.rawMessage` | string |  |
| `input.lyrics` | string |  |
| `input.styleAudio` | string |  |
| `input.stylePrompt` | string |  |
| `logs` | array<object> |  |
| `meta.createdAt` | string |  |
| `meta.endedAt` | string |  |
| `meta.isUsingPrivatePool` | boolean |  |
| `meta.startedAt` | string |  |
| `meta.usage.consume` | number |  |
| `meta.usage.frozen` | number |  |
| `meta.usage.type` | string |  |
| `model` | string |  |
| `output` | object |  |
| `status` | string |  |
| `taskId` | string |  |
| `taskType` | string |  |

## Native endpoint

Through the native PiAPI/DiffRhythm API, this operation is `GET /api/v1/task/{task_id}` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-task.md) for the provider-specific parameters and requirements.

