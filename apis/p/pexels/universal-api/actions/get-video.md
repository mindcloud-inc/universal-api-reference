# Pexels: Get Video

Retrieves a video from Pexels by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pexels `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pexels/actions/get-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Numeric Pexels video ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avg_color": "string",
      "duration": 1,
      "full_res": "string",
      "height": 1,
      "id": 1,
      "image": "string",
      "tags": [
        "string"
      ],
      "url": "https://example.com",
      "user": {},
      "video_files": [
        {}
      ],
      "video_pictures": [
        {}
      ],
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avg_color` | string | Average color when provided by Pexels. |
| `duration` | number | Video duration in seconds. |
| `full_res` | string | Full-resolution video URL when provided by Pexels. |
| `height` | number | Video height in pixels. |
| `id` | number | Pexels video ID. |
| `image` | string | Video preview image URL. |
| `tags` | array<string> | Tags returned by Pexels for the video. |
| `url` | string | Pexels URL for the video. |
| `user` | object | Videographer information. |
| `video_files` | array<object> | Available video file versions. |
| `video_pictures` | array<object> | Preview images for the video. |
| `width` | number | Video width in pixels. |

## Native endpoint

Through the native Pexels API, this operation is `GET /v1/videos/videos/:id` (base URL `https://api.pexels.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

