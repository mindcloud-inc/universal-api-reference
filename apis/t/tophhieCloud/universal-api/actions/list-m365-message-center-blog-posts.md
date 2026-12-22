# Tophhie Cloud: List M365 Message Center Blog Posts

Retrieves Microsoft 365 Message Center blog posts from Tophhie Cloud.

```
POST https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/list-m365-message-center-blog-posts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tophhie Cloud `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/list-m365-message-center-blog-posts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tophhieCloud/actions/list-m365-message-center-blog-posts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `page` | number | no | Specific page from the results. Default: `1`. |
| `limit` | number | no | Number of posts to return. Default: `15`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next_page": "https://example.com",
      "posts": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `next_page` | string | URL for the next page of posts. |
| `posts` | array<object> | Microsoft 365 Message Center blog post rows. |

## Native endpoint

Through the native Tophhie Cloud API, this operation is `GET /blog/posts/m365-message-center` (base URL `https://api.tophhie.cloud`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-m365-message-center-blog-posts.md) for the provider-specific parameters and requirements.

