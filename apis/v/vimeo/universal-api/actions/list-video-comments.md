# Vimeo: List Video Comments

Retrieves comments on a Vimeo video.

```
POST https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vimeo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": "247950140"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-video-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": "247950140"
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
| `videoId` | number | yes | The ID of the video. Example: `247950140`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `direction` | list | no | The sort direction of the results. One of: `asc`, `desc`. Example: `asc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdOn": "2026-05-07T12:00:00.000Z",
      "deletedOn": "2026-05-07T12:00:00.000Z",
      "lastEditedOn": "2026-05-07T12:00:00.000Z",
      "link": "https://example.com",
      "metadata": {},
      "text": "string",
      "uri": "string",
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdOn` | date | Comment creation time. |
| `deletedOn` | date | Comment deletion time. |
| `lastEditedOn` | date | Comment last edit time. |
| `link` | string | Comment permalink. |
| `metadata` | object | Comment metadata. |
| `text` | string | Comment text. |
| `uri` | string | Comment URI. |
| `user` | object | Comment author. |

## Native endpoint

Through the native Vimeo API, this operation is `GET /videos/:video_id/comments` (base URL `https://api.vimeo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-video-comments.md) for the provider-specific parameters and requirements.

