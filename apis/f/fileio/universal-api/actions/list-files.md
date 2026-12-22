# File.io: List Files

Retrieves files from File.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/fileio/actions/list-files/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a File.io `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/fileio/actions/list-files/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/fileio/actions/list-files/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "autoDelete": true,
      "created": "2026-05-07T12:00:00.000Z",
      "downloads": 1,
      "expires": "2026-05-07T12:00:00.000Z",
      "expiry": "string",
      "id": "string",
      "key": "string",
      "link": "https://example.com",
      "maxDownloads": 1,
      "mimeType": "string",
      "modified": "2026-05-07T12:00:00.000Z",
      "name": "Ava Chen",
      "size": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `autoDelete` | boolean | Whether File.io auto-deletes the file. |
| `created` | date | Creation timestamp. |
| `downloads` | number | Number of downloads. |
| `expires` | date | Expiration timestamp. |
| `expiry` | string | Human-readable expiration window. |
| `id` | string | File identifier. |
| `key` | string | File.io download key. |
| `link` | string | Shareable File.io link. |
| `maxDownloads` | number | Maximum downloads before expiration. |
| `mimeType` | string | File MIME type. |
| `modified` | date | Last modification timestamp. |
| `name` | string | File name. |
| `size` | number | File size in bytes. |

## Native endpoint

Through the native File.io API, this operation is `GET /` (base URL `https://file.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-files.md) for the provider-specific parameters and requirements.

