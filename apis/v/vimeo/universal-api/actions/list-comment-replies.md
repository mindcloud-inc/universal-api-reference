# Vimeo: List Comment Replies

Retrieves replies to a Vimeo video comment.

```
POST https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-comment-replies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vimeo `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-comment-replies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "videoId": 1,
    "commentId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vimeo/actions/list-comment-replies/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "videoId": 1,
      "commentId": 1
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
| `videoId` | number | yes | The ID of the video. |
| `commentId` | number | yes | The ID of the comment. |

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
      "resourceKey": "string",
      "text": "string",
      "type": "string",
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
| `createdOn` | date | When the reply was created. |
| `deletedOn` | date | When the reply was deleted, when present. |
| `lastEditedOn` | date | When the reply was last edited, when present. |
| `link` | string | The public Vimeo URL for the reply. |
| `metadata` | object | The reply metadata connections and interactions. |
| `resourceKey` | string | The Vimeo resource key for the reply. |
| `text` | string | The reply text. |
| `type` | string | The Vimeo resource type. |
| `uri` | string | The reply URI. |
| `user` | object | The user who wrote the reply. |

## Native endpoint

Through the native Vimeo API, this operation is `GET /videos/:video_id/comments/:comment_id/replies` (base URL `https://api.vimeo.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-comment-replies.md) for the provider-specific parameters and requirements.

