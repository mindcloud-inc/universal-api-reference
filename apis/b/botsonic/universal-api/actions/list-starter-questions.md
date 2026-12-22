# Botsonic: List Starter Questions

Retrieves all starter questions from Botsonic.

```
POST https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-starter-questions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botsonic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-starter-questions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botsonic/actions/list-starter-questions/run', {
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
| `searchQuery` | string | no | Optional search query. Example: `pricing`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sortBy` | string | no | Starter-question field to sort by. Example: `created_at`. |
| `sortOrder` | string | no | Sort direction. Example: `desc`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "filter_by": [
        "string"
      ],
      "items": [
        {}
      ],
      "num_timed_out": 1,
      "page": 1,
      "pages": 1,
      "search_value": "string",
      "sitemap_root_url": "https://example.com",
      "size": 1,
      "sort_by": "string",
      "sort_order": "string",
      "total": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `filter_by` | array<string> | Applied filters. |
| `items` | array<object> | Starter question records. |
| `num_timed_out` | number | Number of timed-out records. |
| `page` | number | Current page. |
| `pages` | number | Total pages. |
| `search_value` | string | Search value. |
| `sitemap_root_url` | string | Sitemap root URL. |
| `size` | number | Page size. |
| `sort_by` | string | Sort field. |
| `sort_order` | string | Sort direction. |
| `total` | number | Total starter questions. |

## Native endpoint

Through the native Botsonic API, this operation is `GET /v1/business/bot-starter-questions/all` (base URL `https://api.botsonic.ai`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-starter-questions.md) for the provider-specific parameters and requirements.

