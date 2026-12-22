# Notion: List Comments

Retrieves comments from the connected Notion workspace.

```
POST https://connect.mindcloud.co/v2/universal/apps/notion/actions/list-comments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notion `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/list-comments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "blockId": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/list-comments/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "blockId": "string"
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
| `blockId` | string | yes | ID of the page or block to list comments for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startCursor` | string | no | Cursor for pagination. |
| `pageSize` | number | no | Maximum number of comments per page (max 100). Default: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hasMore": true,
      "nextCursor": "string",
      "object": "string",
      "results": [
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
| `hasMore` | boolean | Whether more comments are available. |
| `nextCursor` | string | Cursor for next page. |
| `object` | string | List wrapper type. |
| `results` | array<object> | Comment results. |

## Native endpoint

Through the native Notion API, this operation is `GET /comments` (base URL `https://api.notion.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-comments.md) for the provider-specific parameters and requirements.

