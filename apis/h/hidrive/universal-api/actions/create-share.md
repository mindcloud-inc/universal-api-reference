# HiDrive: Create Share

Creates a new share in HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/create-share/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/create-share/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/create-share/run', {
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
| `password` | string | no | Optional share password. |
| `path` | string | no | Directory path to share. |
| `pid` | string | no | Directory public ID to share. |
| `ttl` | number | no | Share expiry in seconds. |
| `maxcount` | number | no | Maximum issued share tokens. |
| `writable` | boolean | no | Allow write access to the shared folder. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "created": 1,
      "file_type": "string",
      "has_password": true,
      "id": "string",
      "is_encrypted": true,
      "maxcount": 1,
      "path": "string",
      "readable": true,
      "share_type": "string",
      "status": "string",
      "uri": "string",
      "writable": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number | Usage count. |
| `created` | number | Creation timestamp. |
| `file_type` | string | Shared object file type. |
| `has_password` | boolean | Whether the share is password protected. |
| `id` | string | Share ID. |
| `is_encrypted` | boolean | Whether the share is encrypted. |
| `maxcount` | number | Maximum usage count. |
| `path` | string | Shared directory path. |
| `readable` | boolean | Whether the share is readable. |
| `share_type` | string | Type of share. |
| `status` | string | Share status. |
| `uri` | string | Share URI. |
| `writable` | boolean | Whether the share is writable. |

## Native endpoint

Through the native HiDrive API, this operation is `POST /share` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-share.md) for the provider-specific parameters and requirements.

