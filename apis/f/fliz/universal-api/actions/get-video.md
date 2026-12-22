# Fliz: Get video

Retrieves a video from your Fliz account.

```
POST https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Fliz `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fliz/actions/get-video/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The UUID of the video to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "error": {},
      "format": "string",
      "id": "string",
      "lang": "string",
      "music": {},
      "remotionConfiguration": {},
      "step": "string",
      "title": "string",
      "url": "https://example.com",
      "voiceId": "string",
      "watermark": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Video category. |
| `createdAt` | date | Creation timestamp. |
| `error` | object | Provider error payload when generation fails. |
| `format` | string | Video output format. |
| `id` | string | Video UUID. |
| `lang` | string | Video language code. |
| `music` | object | Music file metadata when present. |
| `remotionConfiguration` | object | Rendering configuration. |
| `step` | string | Current processing step. |
| `title` | string | Video title. |
| `url` | string | Rendered video URL when available. |
| `voiceId` | string | Voice ID used by the video. |
| `watermark` | object | Watermark metadata when present. |

## Native endpoint

Through the native Fliz API, this operation is `GET /api/rest/videos/:id` (base URL `https://app.fliz.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video.md) for the provider-specific parameters and requirements.

