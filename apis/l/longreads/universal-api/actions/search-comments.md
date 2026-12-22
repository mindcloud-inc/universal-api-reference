# Longreads: Search Comments

Finds Longreads comments by search text.

```
POST https://connect.mindcloud.co/v2/universal/apps/longreads/actions/search-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Longreads `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/longreads/actions/search-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "search": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/longreads/actions/search-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "search": "string"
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
| `search` | string | yes | Text to search in comments. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "author_name": "Ava Chen",
      "content": {},
      "date": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "link": "https://example.com",
      "parent": 1,
      "post": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `author_name` | string |  |
| `content` | object |  |
| `date` | date |  |
| `id` | number |  |
| `link` | string |  |
| `parent` | number |  |
| `post` | number |  |

## Native endpoint

Through the native Longreads API, this operation is `GET /wp/v2/comments` (base URL `https://longreads.com/wp-json`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-comments.md) for the provider-specific parameters and requirements.

