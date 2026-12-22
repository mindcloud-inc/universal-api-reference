# PixelBin.io: Upload File

Creates a new uploaded file in PixelBin.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/file-upload/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixelBin.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/file-upload/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "file": "C:\\\\Users\\\\pablo\\\\AppData\\\\Local\\\\Temp\\\\pixelbin-direct-upload-probe.jpeg"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/file-upload/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "file": "C:\\\\Users\\\\pablo\\\\AppData\\\\Local\\\\Temp\\\\pixelbin-direct-upload-probe.jpeg"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `access` | string | no | Access level for the uploaded asset. Default: `private`. |
| `file` | file | yes | Asset file stream or binary payload to upload. Default: `C:\\\\Users\\\\pablo\\\\AppData\\\\Local\\\\Temp\\\\pixelbin-direct-upload-probe.jpeg`. |
| `filenameOverride` | boolean | no | Whether to append a unique suffix when a matching file name already exists. |
| `metadata` | object | no | Metadata object to associate with the upload. |
| `name` | string | no | Name for the uploaded asset. Default: `codex-direct-upload-probe`. |
| `overwrite` | boolean | no | Whether to overwrite an existing asset with the same name. |
| `path` | string | no | Path where the uploaded asset should be stored. Default: `__mindcloud_probe`. |
| `tags[]` | array<string> | no | Tags to associate with the upload. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "_id": "string",
      "access": "string",
      "fileId": "string",
      "format": "string",
      "metadata": {},
      "name": "Ava Chen",
      "path": "string",
      "size": 1,
      "tags": [
        "string"
      ],
      "thumbnail": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `_id` | string | PixelBin file record ID. |
| `access` | string | Asset access level. |
| `fileId` | string | Combined PixelBin file path and name. |
| `format` | string | File format. |
| `metadata` | object | Metadata associated with the uploaded file. |
| `name` | string | File name. |
| `path` | string | Containing folder path. |
| `size` | number | File size in bytes. |
| `tags` | array<string> | Tags associated with the uploaded file. |
| `thumbnail` | string | Thumbnail URL when PixelBin provides one. |
| `url` | string | PixelBin CDN URL for the file. |

## Native endpoint

Through the native PixelBin.io API, this operation is `POST /service/platform/assets/v1.0/upload/direct` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/file-upload.md) for the provider-specific parameters and requirements.

