# GAN.AI: Get Avatar Video Details

Retrieves details for an avatar video in GAN.AI.

```
POST https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-video-details/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GAN.AI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-video-details/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "inferenceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gANAI/actions/get-avatar-video-details/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "inferenceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `inferenceId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioUrl": "https://example.com",
      "avatarId": "string",
      "avatarTitle": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "downloadableSegmentationVideoLinks": "https://example.com",
      "downloadableVideoLink": "https://example.com",
      "downloadableVideoLinks": "https://example.com",
      "inferenceId": "string",
      "inputText": "string",
      "segmentationVideos": "string",
      "status": "string",
      "thumbnail": "string",
      "title": "string",
      "ttsInferenceId": "string",
      "video": "string",
      "videoMetadata": {
        "duration": 1,
        "orientation": "string"
      },
      "videos": {
        "default": "string",
        "landscape": "string",
        "portrait": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioUrl` | string |  |
| `avatarId` | string |  |
| `avatarTitle` | string |  |
| `createdAt` | date |  |
| `downloadableSegmentationVideoLinks` | string |  |
| `downloadableVideoLink` | string |  |
| `downloadableVideoLinks` | string |  |
| `inferenceId` | string |  |
| `inputText` | string |  |
| `segmentationVideos` | string |  |
| `status` | string |  |
| `thumbnail` | string |  |
| `title` | string |  |
| `ttsInferenceId` | string |  |
| `video` | string |  |
| `videoMetadata.duration` | number |  |
| `videoMetadata.orientation` | string |  |
| `videos.default` | string |  |
| `videos.landscape` | string |  |
| `videos.portrait` | string |  |

## Native endpoint

Through the native GAN.AI API, this operation is `GET /v1/avatars/inference_details` (base URL `https://os.gan.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-avatar-video-details.md) for the provider-specific parameters and requirements.

