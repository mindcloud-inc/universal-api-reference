# Vadootv: Get video URL

Retrieves a generated video URL from Vadootv.

```
POST https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-video-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vadootv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-video-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "vid or request_id from a generation response"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vadootv/actions/get-video-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "vid or request_id from a generation response"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The video ID returned by a generation endpoint. Example: `vid or request_id from a generation response`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "error": "string",
      "progress": 1,
      "status": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `error` | string | Error message when generation fails. |
| `progress` | number | Progress percent when the video is still processing. |
| `status` | string | Video generation status. |
| `url` | string | Rendered video URL when complete. |

## Native endpoint

Through the native Vadootv API, this operation is `GET /api/get_video_url` (base URL `https://aiapi.vadoo.tv`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-url.md) for the provider-specific parameters and requirements.

