# Speak Ai: Get Upload Signed URL

Retrieves an upload signed URL from Speak Ai.

```
POST https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-upload-signed-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Speak Ai `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-upload-signed-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "isVideo": "false",
    "filename": "Ava Chen",
    "mimeType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/speakAi/actions/get-upload-signed-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "isVideo": "false",
      "filename": "Ava Chen",
      "mimeType": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `isVideo` | boolean | yes | Whether the upload target is a video file instead of audio. Default: `false`. |
| `filename` | string | yes | Filename including the extension for the signed upload target. |
| `mimeType` | string | yes | File MIME type such as audio/mp3 or video/mp4. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filename": "Ava Chen",
      "preSignedUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filename` | string |  |
| `preSignedUrl` | string |  |

## Native endpoint

Through the native Speak Ai API, this operation is `GET /media/upload/signedurl` (base URL `https://api.speakai.co/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-upload-signed-url.md) for the provider-specific parameters and requirements.

