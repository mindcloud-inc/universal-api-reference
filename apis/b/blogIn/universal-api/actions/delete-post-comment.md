# BlogIn: Delete Post Comment

Deletes a comment from a BlogIn post.

```
POST https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-post-comment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlogIn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-post-comment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "postId": 1,
    "commentId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blogIn/actions/delete-post-comment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "postId": 1,
      "commentId": 1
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
| `commentId` | number | yes | The ID of the comment to delete. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native BlogIn API returns.

## Native endpoint

Through the native BlogIn API, this operation is `DELETE /posts/:postId/comments/:commentId` (base URL `https://blogin.co/api/rest`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-post-comment.md) for the provider-specific parameters and requirements.

