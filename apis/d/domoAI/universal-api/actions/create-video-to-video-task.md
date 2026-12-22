# DomoAI: Create Video to Video Task

Creates a new video-to-video task in DomoAI.

```
POST https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/create-video-to-video-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a DomoAI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/create-video-to-video-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "model": "anime-v1.2",
    "video.domoaiUri": "string",
    "seconds": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/domoAI/actions/create-video-to-video-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "model": "anime-v1.2",
      "video.domoaiUri": "string",
      "seconds": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `model` | list | yes | The DomoAI video-to-video model version. One of: `anime-v1.2`, `anime-v10`, `anime-v5.5`, `anime-v9.1`, `illustration-v19`, `illustration-v20`, `illustration-v8.1`, `illustration-v9.1`. |
| `video.domoaiUri` | string | yes | A domoai_uri from the Upload File action. |
| `seconds` | number | yes | Output video duration in seconds. |
| `prompt` | string | no | Optional prompt describing the desired style transformation. |
| `aspectRatio` | list | no | Output video aspect ratio. One of: `16:9`, `1:1`, `3:4`, `4:3`, `9:16`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `video.bytesBase64Encoded` | string | no | Base64-encoded video bytes. |
| `callbackUrl` | string | no | Optional URL that DomoAI should notify when task status changes. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native DomoAI API returns.

## Native endpoint

Through the native DomoAI API, this operation is `POST /v1/video/video2video` (base URL `https://api.domoai.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-video-to-video-task.md) for the provider-specific parameters and requirements.

