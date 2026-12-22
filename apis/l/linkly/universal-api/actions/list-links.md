# Linkly: List Links

Retrieves links from Linkly.

```
POST https://connect.mindcloud.co/v2/universal/apps/linkly/actions/list-links/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Linkly `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/linkly/actions/list-links/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/linkly/actions/list-links/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search query to filter links. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "links": [
        {}
      ],
      "pageNumber": 1,
      "pageSize": 1,
      "totalEntries": 1,
      "totalPages": 1,
      "totalRows": 1,
      "workspaceLinkCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `links` | array<object> | Links returned for the current page. |
| `pageNumber` | number | Current page number. |
| `pageSize` | number | Number of rows requested per page. |
| `totalEntries` | number | Total matching entries. |
| `totalPages` | number | Total number of pages. |
| `totalRows` | number | Total rows in the response set. |
| `workspaceLinkCount` | number | Total link count for the workspace. |

## Native endpoint

Through the native Linkly API, this operation is `GET /workspace/:workspace_id/list_links` (base URL `https://app.linklyhq.com/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-links.md) for the provider-specific parameters and requirements.

