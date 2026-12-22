# Frame.io v4: List Comments

Retrieves comments for a file in Frame.io v4.

```
POST https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Frame.io v4 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "string",
    "fileId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/frameioV4/actions/list-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "string",
      "fileId": "string"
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
| `accountId` | string | yes |  |
| `fileId` | string | yes |  |
| `timestampAsTimecode` | boolean | no |  |
| `include` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "annotation": "string",
      "completedAt": "2026-05-07T12:00:00.000Z",
      "completerId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "fileId": "string",
      "id": "string",
      "owner": {
        "active": true,
        "adobeUserId": "string",
        "avatarUrl": "https://example.com",
        "email": "ava@example.com",
        "id": "string",
        "name": "Ava Chen"
      },
      "page": 1,
      "replies": [
        [
          {}
        ]
      ],
      "text": "string",
      "textEditedAt": "2026-05-07T12:00:00.000Z",
      "timestamp": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `annotation` | string |  |
| `completedAt` | date | Completion timestamp |
| `completerId` | string | ID of user who marked the comment as completed |
| `createdAt` | date | Creation timestamp |
| `fileId` | string | File ID |
| `id` | string | Comment ID |
| `owner` | object | User details |
| `owner.active` | boolean | User active status |
| `owner.adobeUserId` | string | Adobe user ID |
| `owner.avatarUrl` | string | User avatar image url |
| `owner.email` | string | User email |
| `owner.id` | string | User ID - can be null for invited users with no frame account |
| `owner.name` | string | User name |
| `page` | number | Document page |
| `replies[]` | array<object> | Replies |
| `replies[].annotation` | string |  |
| `replies[].completedAt` | date | Completion timestamp |
| `replies[].completerId` | string | ID of user who marked the comment as completed |
| `replies[].createdAt` | date | Creation timestamp |
| `replies[].fileId` | string | File ID |
| `replies[].id` | string | Comment ID |
| `replies[].page` | number | Document page |
| `replies[].text` | string | Comment text |
| `replies[].textEditedAt` | date | Text edited timestamp |
| `replies[].timestamp` | string | Comment timecode in media. Only allowed when file type is 'audio', 'stream', or 'video'. |
| `replies[].updatedAt` | date | Update timestamp |
| `text` | string | Comment text |
| `textEditedAt` | date | Text edited timestamp |
| `timestamp` | string | Comment timecode in media. Only allowed when file type is 'audio', 'stream', or 'video'. |
| `updatedAt` | date | Update timestamp |

## Native endpoint

Through the native Frame.io v4 API, this operation is `GET /accounts/:accountId/files/:fileId/comments` (base URL `https://api.frame.io/v4`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

