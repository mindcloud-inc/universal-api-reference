# Pinterest: List Boards

Retrieves the current user's boards from Pinterest.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/list-boards/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinterest `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/list-boards/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinterest/actions/list-boards/run', {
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
      "boardPinsModifiedAt": "2026-05-07T12:00:00.000Z",
      "collaboratorCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "followerCount": 1,
      "id": "string",
      "media": {
        "imageCoverUrl": "https://example.com",
        "pinThumbnailUrls": [
          "https://example.com"
        ]
      },
      "name": "Ava Chen",
      "owner": {
        "username": "Ava Chen"
      },
      "pinCount": 1,
      "privacy": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boardPinsModifiedAt` | date |  |
| `collaboratorCount` | number |  |
| `createdAt` | date |  |
| `description` | string |  |
| `followerCount` | number |  |
| `id` | string |  |
| `media.imageCoverUrl` | string |  |
| `media.pinThumbnailUrls[]` | string |  |
| `name` | string |  |
| `owner.username` | string |  |
| `pinCount` | number |  |
| `privacy` | string |  |

## Native endpoint

Through the native Pinterest API, this operation is `GET boards` (base URL `https://api.pinterest.com/v5`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-boards.md) for the provider-specific parameters and requirements.

