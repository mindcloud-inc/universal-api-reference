# arXiv: Filter ID List By Search Query

Finds arXiv papers from an ID list matching a query.

```
POST https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/filter-id-list-by-search-query/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a arXiv `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/filter-id-list-by-search-query/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchQuery": "cat:cs.LG",
    "idList": "2501.01234,hep-th/9901001"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/filter-id-list-by-search-query/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchQuery": "cat:cs.LG",
      "idList": "2501.01234,hep-th/9901001"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `searchQuery` | string | yes | Full arXiv search expression used to filter the provided ID list. Example: `cat:cs.LG`. |
| `idList` | string | yes | Comma-separated arXiv paper IDs to filter. Example: `2501.01234,hep-th/9901001`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "arxiv:comment": "string",
      "arxiv:primary_category": {},
      "author": [
        {}
      ],
      "category": [
        {}
      ],
      "id": "string",
      "published": "2026-05-07T12:00:00.000Z",
      "summary": "string",
      "title": "string",
      "updated": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `arxiv:comment` | string |  |
| `arxiv:primary_category` | object |  |
| `author` | array<object> |  |
| `category` | array<object> |  |
| `id` | string |  |
| `published` | date |  |
| `summary` | string |  |
| `title` | string |  |
| `updated` | date |  |

## Native endpoint

Through the native arXiv API, this operation is `GET /query` (base URL `https://export.arxiv.org/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/filter-id-list-by-search-query.md) for the provider-specific parameters and requirements.

