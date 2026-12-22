# Todoist: List Comments

Retrieves comments from Todoist.

```
POST https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Todoist `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-comments/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/todoist/actions/list-comments/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectId` | string | no | Project ID to list comments from. Use either Project ID or Task ID. |
| `taskId` | string | no | Task ID to list comments from. Use either Task ID or Project ID. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `cursor` | string | no | Cursor for the next page of results. |
| `limit` | number | no | Maximum number of results to return. |
| `publicKey` | string | no | Public key used for shared-resource access where applicable. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "content": "string",
      "fileAttachment": {},
      "id": "string",
      "postedAt": "2026-05-07T12:00:00.000Z",
      "postedUid": "string",
      "projectId": "string",
      "taskId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `content` | string | Comment content |
| `fileAttachment` | object | Attached file metadata when present |
| `id` | string | Comment ID |
| `postedAt` | date | Comment creation timestamp |
| `postedUid` | string | User ID that posted the comment |
| `projectId` | string | Project ID for the comment |
| `taskId` | string | Task ID for the comment |

## Native endpoint

Through the native Todoist API, this operation is `GET /api/v1/comments` (base URL `https://api.todoist.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

