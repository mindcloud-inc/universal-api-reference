# Files.com: List Requests by Folder Path

Retrieves requests for a folder path from Files.com.

```
POST https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-requests-by-folder-path/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Files.com `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-requests-by-folder-path/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/filescom/actions/list-requests-by-folder-path/run', {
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
| `mine` | boolean | no | When true, return only requests owned by the current Files.com user. |
| `path` | string | yes | Folder path without leading or trailing slashes. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "automation_id": 1,
      "destination": "string",
      "group_ids": "string",
      "id": 1,
      "path": "string",
      "source": "string",
      "user_display_name": "Ava Chen",
      "user_ids": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `automation_id` | number |  |
| `destination` | string |  |
| `group_ids` | string |  |
| `id` | number |  |
| `path` | string |  |
| `source` | string |  |
| `user_display_name` | string |  |
| `user_ids` | string |  |

## Native endpoint

Through the native Files.com API, this operation is `GET /requests/folders/:path` (base URL `{{credentials.siteUrl}}/api/rest/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-requests-by-folder-path.md) for the provider-specific parameters and requirements.

