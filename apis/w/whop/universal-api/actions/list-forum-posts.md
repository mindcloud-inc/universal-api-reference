# Whop: List Forum Posts

Retrieves forum posts from the Whop platform.

```
POST https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-forum-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Whop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-forum-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "experienceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whop/actions/list-forum-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "experienceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `experienceId` | string | yes | The unique identifier of the experience to list forum posts for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "commentCount": 1,
      "content": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "isEdited": true,
      "isPinned": true,
      "isPosterAdmin": true,
      "likeCount": 1,
      "parentId": "string",
      "title": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "user": {
        "id": "string",
        "name": "Ava Chen",
        "username": "Ava Chen"
      },
      "viewCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `commentCount` | number |  |
| `content` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `isEdited` | boolean |  |
| `isPinned` | boolean |  |
| `isPosterAdmin` | boolean |  |
| `likeCount` | number |  |
| `parentId` | string |  |
| `title` | string |  |
| `updatedAt` | date |  |
| `user` | object |  |
| `user.id` | string |  |
| `user.name` | string |  |
| `user.username` | string |  |
| `viewCount` | number |  |

## Native endpoint

Through the native Whop API, this operation is `GET /api/v1/forum_posts` (base URL `https://api.whop.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-forum-posts.md) for the provider-specific parameters and requirements.

