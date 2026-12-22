# Notion: Search

Finds pages and data sources in Notion by title.

```
POST https://connect.mindcloud.co/v2/universal/apps/notion/actions/search/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Notion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/notion/actions/search/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/notion/actions/search/run', {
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
| `query` | string | no | Text to search for in titles and content. Example: `project roadmap`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `filterProperty` | list | no | Property type to filter by. One of: `object`. Example: `object`. |
| `filterValue` | list | no | Object value to filter search results. One of: `data_source`, `page`. Example: `data_source`. |
| `sortDirection` | list | no | Sort direction for result ordering. One of: `ascending`, `descending`. Example: `ascending`. |
| `sortTimestamp` | list | no | Timestamp field used for sorting. One of: `last_edited_time`. Example: `last_edited_time`. |
| `pageSize` | number | no | Number of results to return (max 100). Default: `100`. Example: `100`. |
| `startCursor` | string | no | Pagination cursor returned by previous response. Example: `d7f7f7f7-7f7f-7f7f-7f7f-d7f7f7f7f7f7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "archived": true,
      "createdBy": {},
      "createdTime": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "inTrash": true,
      "isLocked": true,
      "lastEditedBy": {},
      "lastEditedTime": "2026-05-07T12:00:00.000Z",
      "object": "string",
      "parent": {},
      "properties": {},
      "publicUrl": "https://example.com",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `archived` | boolean |  |
| `createdBy` | object |  |
| `createdTime` | date |  |
| `id` | string |  |
| `inTrash` | boolean |  |
| `isLocked` | boolean |  |
| `lastEditedBy` | object |  |
| `lastEditedTime` | date |  |
| `object` | string |  |
| `parent` | object |  |
| `properties` | object |  |
| `publicUrl` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Notion API, this operation is `POST /search` (base URL `https://api.notion.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search.md) for the provider-specific parameters and requirements.

