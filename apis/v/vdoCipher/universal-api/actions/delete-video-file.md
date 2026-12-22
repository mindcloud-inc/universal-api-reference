# VdoCipher: Delete Video File

Deletes an existing video file from VdoCipher.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/delete-video-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/delete-video-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "string",
    "fileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/delete-video-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "string",
      "fileId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `videoId` | string | yes |  |
| `fileId` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bitrate": 1,
      "enabled": true,
      "format": "string",
      "height": 1,
      "id": "string",
      "isDeletable": true,
      "isDownloadable": true,
      "size": "string",
      "width": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bitrate` | number |  |
| `enabled` | boolean |  |
| `format` | string |  |
| `height` | number |  |
| `id` | string |  |
| `isDeletable` | boolean |  |
| `isDownloadable` | boolean |  |
| `size` | string |  |
| `width` | number |  |

## Native endpoint

Through the native VdoCipher API, this operation is `DELETE /videos/:videoId/files/:fileId` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-video-file.md) for the provider-specific parameters and requirements.

