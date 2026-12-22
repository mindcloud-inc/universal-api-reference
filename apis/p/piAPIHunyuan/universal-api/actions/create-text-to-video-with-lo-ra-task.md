# PiAPI/Hunyuan: Create Text to Video with LoRA Task



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIHunyuan/actions/create-text-to-video-with-lo-ra-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Hunyuan `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIHunyuan/actions/create-text-to-video-with-lo-ra-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.prompt": "string",
    "input.lora_settings[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIHunyuan/actions/create-text-to-video-with-lo-ra-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.prompt": "string",
      "input.lora_settings[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `input.prompt` | string | yes |  |
| `input.lora_settings[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "output": {},
      "status": "string",
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `output` | object | Task output payload when available |
| `status` | string | Initial task status |
| `taskId` | string | Created PiAPI task identifier |

## Native endpoint

Through the native PiAPI/Hunyuan API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-text-to-video-with-lo-ra-task.md) for the provider-specific parameters and requirements.

