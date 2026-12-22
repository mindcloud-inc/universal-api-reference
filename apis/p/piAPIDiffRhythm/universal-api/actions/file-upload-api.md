# PiAPI/DiffRhythm: File Upload API

Creates a temporary file upload in PiAPI/DiffRhythm.

```
POST https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/file-upload-api/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PiAPI/DiffRhythm `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/file-upload-api/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fileName": "Ava Chen",
    "fileData": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/piAPIDiffRhythm/actions/file-upload-api/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fileName": "Ava Chen",
      "fileData": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `fileName` | string | yes | File name including a supported extension such as `.mp3`, `.wav`, `.png`, or `.jpg`. |
| `fileData` | string | yes | Base64-encoded file content. PiAPI also accepts a matching data URI. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `url` | string |  |

## Native endpoint

Through the native PiAPI/DiffRhythm API, this operation is `POST https://upload.theapi.app/api/ephemeral_resource` (base URL `https://api.piapi.ai`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/file-upload-api.md) for the provider-specific parameters and requirements.

