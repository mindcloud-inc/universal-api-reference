# Twitch: List Followed Streams

Retrieves followed live streams from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-followed-streams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-followed-streams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-followed-streams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string"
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
| `userId` | string | yes | The ID of the user whose followed live streams you want to get. |
| `first` | number | no | The maximum number of items to return per page. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | string | no | The cursor used to get the next page of results. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": [
        {
          "gameId": "string",
          "gameName": "Ava Chen",
          "id": "string",
          "isMature": true,
          "language": "string",
          "startedAt": "string",
          "tagIds": [
            "string"
          ],
          "tags": [
            "string"
          ],
          "thumbnailUrl": "https://example.com",
          "title": "string",
          "type": "string",
          "userId": "string",
          "userLogin": "string",
          "userName": "Ava Chen",
          "viewerCount": 1
        }
      ],
      "pagination": {
        "cursor": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | array<object> | Followed live stream rows. |
| `data[].gameId` | string | Game or category identifier. |
| `data[].gameName` | string | Game or category name. |
| `data[].id` | string | Stream identifier. |
| `data[].isMature` | boolean | Whether the stream is flagged as mature. |
| `data[].language` | string | Stream language code. |
| `data[].startedAt` | string | Timestamp when the stream started. |
| `data[].tagIds` | array<string> | Deprecated tag identifier list. |
| `data[].tags` | array<string> | Stream tags. |
| `data[].thumbnailUrl` | string | Preview thumbnail URL. |
| `data[].title` | string | Stream title. |
| `data[].type` | string | Stream type. |
| `data[].userId` | string | Broadcaster user identifier. |
| `data[].userLogin` | string | Broadcaster login name. |
| `data[].userName` | string | Broadcaster display name. |
| `data[].viewerCount` | number | Current viewer count. |
| `pagination` | object | Pagination cursor payload. |
| `pagination.cursor` | string | Cursor for the next page of results. |

## Native endpoint

Through the native Twitch API, this operation is `GET /streams/followed` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-followed-streams.md) for the provider-specific parameters and requirements.

