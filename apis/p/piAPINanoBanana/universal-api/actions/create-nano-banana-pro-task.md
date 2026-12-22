# PiAPI/NanoBanana: Create Nano Banana Pro Task



```
POST https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/create-nano-banana-pro-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/NanoBanana `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/create-nano-banana-pro-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "input.prompt": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPINanoBanana/actions/create-nano-banana-pro-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "input.prompt": "string"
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
| `input.outputFormat` | string | no |  |
| `input.aspectRatio` | string | no |  |
| `input.resolution` | string | no |  |
| `input.safetyLevel` | string | no |  |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `config.webhookConfig.endpoint` | string | no |  |
| `config.webhookConfig.secret` | string | no |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native PiAPI/NanoBanana API returns.

## Native endpoint

Through the native PiAPI/NanoBanana API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-nano-banana-pro-task.md) for the provider-specific parameters and requirements.

