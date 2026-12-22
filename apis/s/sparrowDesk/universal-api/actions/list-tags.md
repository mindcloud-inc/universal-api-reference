# SparrowDesk: List Tags

Retrieves tags from SparrowDesk.

```
POST https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-tags/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SparrowDesk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sparrowDesk/actions/list-tags/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": 1,
      "id": 1,
      "name": "Ava Chen",
      "pages": {
        "nextCursor": "string",
        "nextUrl": "https://example.com",
        "perPage": 1
      },
      "totalCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | number | Creation timestamp. |
| `id` | number | Tag ID. |
| `name` | string | Tag name. |
| `pages.nextCursor` | string | Cursor for the next page. |
| `pages.nextUrl` | string | Next page URL. |
| `pages.perPage` | number | Page size. |
| `totalCount` | number | Total number of tags. |

## Native endpoint

Through the native SparrowDesk API, this operation is `GET /tags` (base URL `https://api.sparrowdesk.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-tags.md) for the provider-specific parameters and requirements.

