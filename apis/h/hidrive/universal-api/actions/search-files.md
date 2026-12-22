# HiDrive: Search Files

Finds files in HiDrive by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/search-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/search-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/search-files/run', {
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
| `category` | string | no | Filter by file category, such as directory. |
| `fields` | string | no | Comma-separated metadata fields to include. |
| `mimeType` | string | no | Filter by MIME type, such as image/*. |
| `path` | string | no | Search root path. |
| `pid` | string | no | HiDrive public ID for the search root. |
| `pattern` | string<string> | no | Filename pattern to search for. Repeat this parameter only if the API caller needs multiple patterns. |
| `limit` | number | no | Maximum number of search results. |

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
      "path": "string",
      "result": [
        {}
      ],
      "size": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `category` | string | Result category. |
| `ctime` | number | Creation timestamp. |
| `id` | string | Result object ID. |
| `mime_type` | string | MIME type for file results. |
| `mtime` | number | Modified timestamp. |
| `path` | string | Result object path. |
| `result` | array<object> | Search result filesystem objects. |
| `size` | number | Result size in bytes. |
| `type` | string | Result filesystem object type. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /search` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-files.md) for the provider-specific parameters and requirements.

