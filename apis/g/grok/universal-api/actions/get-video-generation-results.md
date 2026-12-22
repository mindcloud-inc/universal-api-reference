# Grok: Get Video Generation Results

Retrieves results for a video generation request from Grok.

```
POST https://connect.mindcloud.co/v2/universal/apps/grok/actions/get-video-generation-results/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Grok `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/grok/actions/get-video-generation-results/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "requestId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/grok/actions/get-video-generation-results/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "requestId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `requestId` | string | yes | Video generation request identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "model": "string",
      "requestId": "string",
      "status": "string",
      "video": {
        "durationSeconds": 1,
        "respectModeration": true,
        "url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `model` | string | Model that produced the video. |
| `requestId` | string | Video generation request identifier. |
| `status` | string | Current lifecycle status for the video generation request. |
| `video` | object | Rendered video details when the request succeeds. |
| `video.durationSeconds` | number | Video duration in seconds. |
| `video.respectModeration` | boolean | Whether the provider moderation policy was enforced for this result. |
| `video.url` | string | Hosted URL for the generated video. |

## Native endpoint

Through the native Grok API, this operation is `GET /v1/videos/:request_id` (base URL `https://api.x.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-generation-results.md) for the provider-specific parameters and requirements.

