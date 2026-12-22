# ZapCap: Get Video Task

Retrieves a video task from ZapCap.

```
POST https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-video-task/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ZapCap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-video-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "video": "string",
    "task": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zapCap/actions/get-video-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "video": "string",
      "task": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `video` | string | yes | ZapCap video ID. |
| `task` | string | yes | ZapCap task ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "downloadUrl": "https://example.com",
      "error": "string",
      "id": "string",
      "language": "string",
      "status": "string",
      "transcript": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `downloadUrl` | string | Rendered video download URL when available. |
| `error` | string | Provider error summary when present. |
| `id` | string | ZapCap task ID. |
| `language` | string | Detected or requested language when present. |
| `status` | string | Current task lifecycle status. |
| `transcript` | string | Transcript download URL when available. |

## Native endpoint

Through the native ZapCap API, this operation is `GET /videos/:videoId/task/:id` (base URL `https://api.zapcap.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-task.md) for the provider-specific parameters and requirements.

