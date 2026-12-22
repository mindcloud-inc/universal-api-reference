# BlogIn: Update Post Comment

Updates a comment on a BlogIn post.

```
POST https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/update-post-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlogIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/update-post-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": 1,
    "commentId": 1,
    "text": "string",
    "author.id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/update-post-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postId": 1,
      "commentId": 1,
      "text": "string",
      "author.id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `postId` | number | yes | The ID of the parent post. |
| `commentId` | number | yes | The ID of the comment to update. |
| `text` | string | yes | The HTML text of the comment. |
| `author.id` | number | yes | The ID of the author of the comment. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "approved": true,
      "approved_at": "string",
      "author": {},
      "created_at": "string",
      "id": 1,
      "parent": 1,
      "text": "string",
      "votes_down": 1,
      "votes_up": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `approved` | boolean |  |
| `approved_at` | string |  |
| `author` | object |  |
| `created_at` | string |  |
| `id` | number |  |
| `parent` | number |  |
| `text` | string |  |
| `votes_down` | number |  |
| `votes_up` | number |  |

## Native endpoint

Through the native BlogIn API, this operation is `POST /posts/:postId/comments/:commentId` (base URL `https://blogin.co/api/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-post-comment.md) for the provider-specific parameters and requirements.

