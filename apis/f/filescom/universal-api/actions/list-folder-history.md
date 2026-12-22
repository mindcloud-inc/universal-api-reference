# Files.com: List Folder History

Retrieves history for a folder from Files.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-folder-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Files.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-folder-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "path": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-folder-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "path": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Cursor token returned by a previous history response page. |
| `display` | string | no | Optional display mode. Files.com supports `full` or `parent`. |
| `endAt` | date | no | Return history entries at or before this timestamp. |
| `path` | string | yes | Folder path without leading or trailing slashes. |
| `perPage` | number | no | Maximum number of history entries to return in one page. |
| `startAt` | date | no | Return history entries at or after this timestamp. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "action": "string",
      "destination": "string",
      "id": 1,
      "interface": "string",
      "path": "string",
      "source": "string",
      "user_id": 1,
      "username": "Ava Chen",
      "when": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `action` | string |  |
| `destination` | string |  |
| `id` | number |  |
| `interface` | string |  |
| `path` | string |  |
| `source` | string |  |
| `user_id` | number |  |
| `username` | string |  |
| `when` | date |  |

## Native endpoint

Through the native Files.com API, this operation is `GET /history/folders/:path` (base URL `{{credentials.siteUrl}}/api/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-folder-history.md) for the provider-specific parameters and requirements.

