# HiDrive: List Directory

Retrieves a directory from HiDrive.

```
POST https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-directory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a HiDrive `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-directory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hidrive/actions/list-directory/run', {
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
| `fields` | string | no | Comma-separated directory fields to include. |
| `members` | string | no | Directory member types to include, such as all. |
| `path` | string | no | Path to the directory. |
| `pid` | string | no | HiDrive public ID for the directory. |
| `sort` | string | no | Sort by name, category, mtime, type, or size. Prefix with - for descending. |
| `limit` | number | no | Maximum number of directory entries to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ctime": 1,
      "id": "string",
      "members": [
        {}
      ],
      "mtime": 1,
      "name": "Ava Chen",
      "parent_id": "string",
      "path": "string",
      "readable": true,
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
| `ctime` | number | Creation timestamp. |
| `id` | string | Directory path-independent object ID. |
| `members` | array<object> | Directory members returned for the requested fields. |
| `mtime` | number | Modified timestamp. |
| `name` | string | Directory name. |
| `parent_id` | string | Parent directory object ID. |
| `path` | string | URL-encoded directory path. |
| `readable` | boolean | Whether the directory is readable. |
| `type` | string | Filesystem object type. |
| `writable` | boolean | Whether the directory is writable. |

## Native endpoint

Through the native HiDrive API, this operation is `GET /dir` (base URL `https://api.hidrive.strato.com/2.1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-directory.md) for the provider-specific parameters and requirements.

