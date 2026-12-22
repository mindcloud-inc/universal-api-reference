# VdoCipher: List Video Files

Lists video files in VdoCipher.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-video-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-video-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/list-video-files/run', {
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
| `videoId` | string | no |  |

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

Through the native VdoCipher API, this operation is `GET /videos/:videoId/files` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-video-files.md) for the provider-specific parameters and requirements.

