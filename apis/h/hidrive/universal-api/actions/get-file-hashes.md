# HiDrive: Get File Hashes

Retrieves file hashes from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-file-hashes/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-file-hashes/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "level": 1,
    "ranges": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/get-file-hashes/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "level": 1,
      "ranges": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `path` | string | no | File path. |
| `pid` | string | no | File public ID. |
| `level` | number | yes | Hash level requested. |
| `ranges` | string | yes | Comma-separated byte ranges. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "chash": "string",
      "level": 1,
      "list": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `chash` | string | Content hash for the requested range set. |
| `level` | number | Hash tree level. |
| `list` | array<array> | Hash entries per requested range. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /file/hash` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-file-hashes.md) for the provider-specific parameters and requirements.

