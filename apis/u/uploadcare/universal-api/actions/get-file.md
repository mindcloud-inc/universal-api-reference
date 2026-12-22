# Uploadcare: Get File

Retrieves a file record from Uploadcare.

```
POST https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-file/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Uploadcare `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-file/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "uuid": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uploadcare/actions/get-file/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "uuid": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `include` | string | no | Include additional file fields such as appdata. |
| `uuid` | string | yes | Uploadcare file UUID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "contentInfo": {},
      "datetimeRemoved": "2026-05-07T12:00:00.000Z",
      "datetimeStored": "2026-05-07T12:00:00.000Z",
      "datetimeUploaded": "2026-05-07T12:00:00.000Z",
      "isImage": true,
      "isReady": true,
      "metadata": {},
      "mimeType": "string",
      "originalFilename": "Ava Chen",
      "originalFileUrl": "https://example.com",
      "size": 1,
      "url": "https://example.com",
      "uuid": "string",
      "variations": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `contentInfo` | object | Detected content information. |
| `datetimeRemoved` | date | Timestamp when the file was removed. |
| `datetimeStored` | date | Timestamp when the file was stored. |
| `datetimeUploaded` | date | Timestamp when the file was uploaded. |
| `isImage` | boolean | Whether the file is an image. |
| `isReady` | boolean | Whether the file is ready for delivery. |
| `metadata` | object | Custom metadata map. |
| `mimeType` | string | Detected MIME type. |
| `originalFilename` | string | Original uploaded filename. |
| `originalFileUrl` | string | Original CDN file URL. |
| `size` | number | File size in bytes. |
| `url` | string | REST API URL for the file. |
| `uuid` | string | Uploadcare file UUID. |
| `variations` | object | Available file variations when present. |

## Native endpoint

Through the native Uploadcare API, this operation is `GET /files/:uuid/` (base URL `https://api.uploadcare.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file.md) for the provider-specific parameters and requirements.

