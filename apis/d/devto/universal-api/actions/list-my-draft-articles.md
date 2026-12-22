# Dev.to: List My Draft Articles

Lists the authenticated user's unpublished Dev.to articles.

```
POST https://connect.mindcloud.co/v2/universal/apps/devto/actions/list-my-draft-articles/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Dev.to `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/devto/actions/list-my-draft-articles/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/devto/actions/list-my-draft-articles/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "description": "string",
      "id": 1,
      "path": "string",
      "published": true,
      "tag_list": [
        "string"
      ],
      "title": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `description` | string |  |
| `id` | number |  |
| `path` | string |  |
| `published` | boolean |  |
| `tag_list` | array<string> |  |
| `title` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Dev.to API, this operation is `GET /articles/me/unpublished` (base URL `https://dev.to/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-my-draft-articles.md) for the provider-specific parameters and requirements.

