# VdoCipher: Get Video File Download Url

Retrieves a video file download URL from VdoCipher.

```
POST https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video-file-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VdoCipher `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video-file-download-url/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vdoCipher/actions/get-video-file-download-url/run', {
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
      "redirect": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `redirect` | string | URL which is valid for 15 minutes. |

## Native endpoint

Through the native VdoCipher API, this operation is `GET /videos/:videoId/files/:fileId` (base URL `https://dev.vdocipher.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-video-file-download-url.md) for the provider-specific parameters and requirements.

