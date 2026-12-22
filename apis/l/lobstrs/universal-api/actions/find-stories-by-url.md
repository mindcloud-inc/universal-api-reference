# lobst.rs: Find Stories by URL

Finds stories in lobst.rs by URL.

```
POST https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/find-stories-by-url/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a lobst.rs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/find-stories-by-url/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "url": "https://github.com/jemalloc/jemalloc/releases/tag/5.3.1"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/find-stories-by-url/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "url": "https://github.com/jemalloc/jemalloc/releases/tag/5.3.1"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `url` | string | yes | Submitted URL to match against Lobsters stories. Example: `https://github.com/jemalloc/jemalloc/releases/tag/5.3.1`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comment_count": 1,
      "comments_url": "https://example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "description_plain": "string",
      "flags": 1,
      "score": 1,
      "short_id": "string",
      "short_id_url": "https://example.com",
      "submitter_user": "string",
      "tags": [
        "string"
      ],
      "title": "string",
      "url": "https://example.com",
      "user_is_author": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comment_count` | number |  |
| `comments_url` | string |  |
| `created_at` | date |  |
| `description` | string |  |
| `description_plain` | string |  |
| `flags` | number |  |
| `score` | number |  |
| `short_id` | string |  |
| `short_id_url` | string |  |
| `submitter_user` | string |  |
| `tags` | array<string> |  |
| `title` | string |  |
| `url` | string |  |
| `user_is_author` | boolean |  |

## Native endpoint

Through the native lobst.rs API, this operation is `GET /stories/url/all.json` (base URL `https://lobste.rs`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/find-stories-by-url.md) for the provider-specific parameters and requirements.

