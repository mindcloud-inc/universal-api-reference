# Unicorn: Delete Blog Post

Deletes an existing blog post from Unicorn.

```
POST https://connect.mindcloud.co/v2/universal/apps/unicorn/actions/delete-blog-post/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unicorn `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unicorn/actions/delete-blog-post/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "seobotPostId": "post-001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unicorn/actions/delete-blog-post/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "seobotPostId": "post-001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `seobotPostId` | string | yes | The unique string identifier assigned when the post was created. Example: `post-001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "new_url": "https://example.com",
      "success": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `new_url` | string | The new URL returned by Unicorn after the delete completes. |
| `success` | boolean | Whether the blog post was deleted successfully. |

## Native endpoint

Through the native Unicorn API, this operation is `DELETE /blog_posts/seobot_hook/:seobot_api_key/:seobot_post_id` (base URL `https://api.unicornplatform.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/delete-blog-post.md) for the provider-specific parameters and requirements.

