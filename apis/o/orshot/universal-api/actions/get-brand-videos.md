# Orshot: Get Brand Videos



```
POST https://connect.mindcloud.co/v2/universal/apps/orshot/actions/get-brand-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Orshot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orshot/actions/get-brand-videos/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orshot/actions/get-brand-videos/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `tag` | string | no | Filter videos by tag. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "directUrl": "https://example.com",
      "duration": 1,
      "fileSize": 1,
      "format": "string",
      "height": 1,
      "id": 1,
      "metadata": {},
      "mimeType": "string",
      "name": "Ava Chen",
      "originalFilename": "Ava Chen",
      "tags": [
        "string"
      ],
      "thumbnailUrl": "https://example.com",
      "userId": "string",
      "width": 1,
      "workspaceId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date | Timestamp when the video asset was created. |
| `directUrl` | string | Direct URL for the stored video asset. |
| `duration` | number | Video duration when available. |
| `fileSize` | number | Video asset file size in bytes. |
| `format` | string | Video file format. |
| `height` | number | Video height when available. |
| `id` | number | Brand video asset identifier. |
| `metadata` | object | Provider metadata returned for the video asset. |
| `mimeType` | string | Video MIME type. |
| `name` | string | Stored asset name. |
| `originalFilename` | string | Original uploaded filename. |
| `tags` | array<string> | Tags assigned to the video asset. |
| `thumbnailUrl` | string | Thumbnail URL when available. |
| `userId` | string | User that created the video asset. |
| `width` | number | Video width when available. |
| `workspaceId` | number | Workspace that owns the video asset. |

## Native endpoint

Through the native Orshot API, this operation is `GET /brand-assets/videos/get` (base URL `https://api.orshot.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-brand-videos.md) for the provider-specific parameters and requirements.

