# PixelBin.io: Delete Files

Deletes multiple files from PixelBin.io storage.

```
POST https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/delete-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a PixelBin.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/delete-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "ids[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pixelBinio/actions/delete-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "ids[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `ids[]` | array<string> | yes | Array of file record IDs to delete. |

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
      "isActive": true,
      "name": "Ava Chen",
      "path": "string",
      "size": 1,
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
| `_id` | string | PixelBin file record ID for each deleted file. |
| `access` | string | Asset access level. |
| `fileId` | string | Combined PixelBin file path and name. |
| `format` | string | File format. |
| `isActive` | boolean | Whether the file was active at delete time. |
| `name` | string | File name. |
| `path` | string | Containing folder path. |
| `size` | number | File size in bytes. |
| `thumbnail` | string | Thumbnail URL when PixelBin provides one. |
| `url` | string | PixelBin CDN URL for the file. |

## Native endpoint

Through the native PixelBin.io API, this operation is `POST /service/platform/assets/v1.0/files/delete` (base URL `https://api.pixelbin.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-files.md) for the provider-specific parameters and requirements.

