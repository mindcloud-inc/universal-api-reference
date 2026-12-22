# HiDrive: Get Metadata

Retrieves file metadata from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-metadata/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-metadata/run', {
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
| `fields` | string | no | Comma-separated metadata fields to include. |
| `path` | string | no | File or folder path. |
| `pid` | string | no | HiDrive public ID for the object. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "category": "string",
      "ctime": 1,
      "id": "string",
      "mime_type": "string",
      "mtime": 1,
      "name": "Ava Chen",
      "parent_id": "string",
      "path": "string",
      "readable": true,
      "size": 1,
      "type": "string",
      "writable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Object category. |
| `ctime` | number | Creation timestamp. |
| `id` | string | Filesystem object ID. |
| `mime_type` | string | MIME type for files. |
| `mtime` | number | Modified timestamp. |
| `name` | string | Object name when requested. |
| `parent_id` | string | Parent object ID. |
| `path` | string | URL-encoded object path. |
| `readable` | boolean | Whether the object is readable. |
| `size` | number | Object size in bytes where available. |
| `type` | string | Filesystem object type. |
| `writable` | boolean | Whether the object is writable. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /meta` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-metadata.md) for the provider-specific parameters and requirements.

