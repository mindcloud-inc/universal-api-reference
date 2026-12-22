# CRUSH: Get Audio Download URL



```
POST https://connect.mindcloud.co/v2/universal/apps/cRUSH/actions/get-audio-download-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CRUSH `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cRUSH/actions/get-audio-download-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "noteId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cRUSH/actions/get-audio-download-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "noteId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `noteId` | string | yes | The CRUSH note ID whose audio download URL should be returned. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "audioDurationSeconds": 1,
      "audioFormat": "string",
      "audioSizeBytes": 1,
      "audioUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `audioDurationSeconds` | number | Duration of the audio in seconds. |
| `audioFormat` | string | Audio container or file format. |
| `audioSizeBytes` | number | Size of the audio file in bytes. |
| `audioUrl` | string | Presigned download URL for the note audio. |

## Native endpoint

Through the native CRUSH API, this operation is `GET /aws/audio` (base URL `https://app.crushthememory.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-audio-download-url.md) for the provider-specific parameters and requirements.

