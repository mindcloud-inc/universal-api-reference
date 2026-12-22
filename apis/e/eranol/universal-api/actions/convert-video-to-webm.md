# Eranol: Convert Video To WebM

Creates a WebM conversion job in Eranol.

```
POST https://connect.mindcloud.co/v2/universal/apps/eranol/actions/convert-video-to-webm/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Eranol `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eranol/actions/convert-video-to-webm/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eranol/actions/convert-video-to-webm/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Video file URL to convert to WebM. Example: `https://interactive-examples.mdn.mozilla.net/media/cc0-videos/flower.mp4`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "jobId": "string",
      "jobType": "string",
      "message": "string",
      "resultUrl": "https://example.com",
      "status": "string",
      "statusUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `jobId` | string | Unique Eranol job identifier. |
| `jobType` | string | Provider job type label. |
| `message` | string | Provider status message. |
| `resultUrl` | string | URL for retrieving the completed job result. |
| `status` | string | Current job state. |
| `statusUrl` | string | URL for polling job status. |

## Native endpoint

Through the native Eranol API, this operation is `POST /ffmpeg/convert/video/to/webm` (base URL `https://eranol.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/convert-video-to-webm.md) for the provider-specific parameters and requirements.

