# PiAPI/Toolkit: Video Remove Background

Creates a video background-removal task in PiAPI/Toolkit.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/video-remove-background/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/Toolkit `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/video-remove-background/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIToolkit/actions/video-remove-background/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoUrl": "https://example.com"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoUrl` | string | yes | Doc-backed PiAPI field for Video Remove Background. |
| `invertOutput` | boolean | no | Doc-backed PiAPI field for Video Remove Background. Default: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "config": {
        "service_mode": "string",
        "webhook_config": {
          "endpoint": "string",
          "secret": "string"
        }
      },
      "error": {
        "code": 1,
        "message": "string",
        "raw_message": "string"
      },
      "input": {
        "invert_output": true,
        "video": "string"
      },
      "meta": {
        "created_at": "2026-05-07T12:00:00.000Z",
        "ended_at": "2026-05-07T12:00:00.000Z",
        "is_using_private_pool": true,
        "started_at": "2026-05-07T12:00:00.000Z",
        "usage": {
          "consume": 1,
          "frozen": 1,
          "type": "string"
        }
      },
      "model": "string",
      "status": "string",
      "task_id": "string",
      "task_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `config.service_mode` | string |  |
| `config.webhook_config.endpoint` | string |  |
| `config.webhook_config.secret` | string |  |
| `error.code` | number |  |
| `error.message` | string |  |
| `error.raw_message` | string |  |
| `input.invert_output` | boolean |  |
| `input.video` | string |  |
| `meta.created_at` | date |  |
| `meta.ended_at` | date |  |
| `meta.is_using_private_pool` | boolean |  |
| `meta.started_at` | date |  |
| `meta.usage.consume` | number |  |
| `meta.usage.frozen` | number |  |
| `meta.usage.type` | string |  |
| `model` | string |  |
| `status` | string |  |
| `task_id` | string |  |
| `task_type` | string |  |

## Native endpoint

Through the native PiAPI/Toolkit API, this operation is `POST /api/v1/task` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/video-remove-background.md) for the provider-specific parameters and requirements.

