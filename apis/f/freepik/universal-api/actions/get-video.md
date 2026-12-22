# Freepik: Get Video

Retrieves detailed video information from Freepik.

```
POST https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Freepik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "208014"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/freepik/actions/get-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "208014"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | Freepik video identifier. Default: `208014`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author": {},
      "created": "2026-05-07T12:00:00.000Z",
      "duration": "string",
      "fps": "string",
      "id": 1,
      "name": "Ava Chen",
      "options": [
        {}
      ],
      "premium": true,
      "previews": [
        {}
      ],
      "quality": "string",
      "tags": [
        {}
      ],
      "thumbnails": [
        {}
      ],
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author` | object | Author details. |
| `created` | date | Creation timestamp. |
| `duration` | string | Video duration. |
| `fps` | string | Frames per second. |
| `id` | number | Video ID. |
| `name` | string | Video name. |
| `options` | array<object> | Available video options. |
| `premium` | boolean | Whether the video is premium. |
| `previews` | array<object> | Preview videos. |
| `quality` | string | Video quality. |
| `tags` | array<object> | Tags. |
| `thumbnails` | array<object> | Thumbnail images. |
| `url` | string | Video page URL. |

## Native endpoint

Through the native Freepik API, this operation is `GET /v1/videos/{{id}}` (base URL `https://api.freepik.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

