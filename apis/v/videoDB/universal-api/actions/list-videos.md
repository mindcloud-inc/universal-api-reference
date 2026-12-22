# VideoDB: List Videos

Retrieves videos from VideoDB.

```
POST https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/list-videos/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a VideoDB `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/list-videos/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/videoDB/actions/list-videos/run', {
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
| `collectionId` | string | no | Collection to scope the video list. Defaults to the built-in default collection. Default: `default`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "collection_id": "string",
      "id": "string",
      "length": "string",
      "name": "Ava Chen",
      "player_link": "https://example.com",
      "player_url": "https://example.com",
      "size": "string",
      "stream_link": "https://example.com",
      "stream_url": "https://example.com",
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `collection_id` | string | Collection identifier. |
| `id` | string | Video identifier. |
| `length` | string | Video length as returned by VideoDB. |
| `name` | string | Video name. |
| `player_link` | string | Player link. |
| `player_url` | string | Player URL. |
| `size` | string | Video size as returned by VideoDB. |
| `stream_link` | string | Stream link. |
| `stream_url` | string | Stream URL. |
| `user_id` | string | Owner identifier. |

## Native endpoint

Through the native VideoDB API, this operation is `GET /video/` (base URL `https://api.videodb.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-videos.md) for the provider-specific parameters and requirements.

