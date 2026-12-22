# arXiv: Search Papers

Finds papers in arXiv by search query.

```
POST https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/search-papers/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a arXiv `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/search-papers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "searchQuery": "all:transformer"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/arXiv/actions/search-papers/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "searchQuery": "all:transformer"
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
| `searchQuery` | string | yes | Required arXiv search expression using the documented prefix syntax such as all:, ti:, au:, abs:, cat:, or submittedDate:[YYYYMMDDTTTT+TO+YYYYMMDDTTTT]. Example: `all:transformer`. |
| `sortBy` | list | no | Optional arXiv sort field. One of: `0`, `1`, `2`. Default: `relevance`. |
| `sortOrder` | list | no | Optional arXiv sort direction. One of: `0`, `1`. Default: `descending`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `idList` | string | no | Optional comma-separated arXiv IDs. When provided with Search Query, arXiv returns only IDs that also match the query. Example: `2501.01234,hep-th/9901001`. |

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
| `arxiv:comment` | string | Optional arXiv comment field. |
| `arxiv:primary_category` | object | Primary arXiv category object. |
| `author` | array<object> | Author list objects containing author names. |
| `category` | array<object> | Category list objects from the Atom feed. |
| `id` | string | Canonical arXiv abstract URL for the paper version. |
| `published` | date | Original submission timestamp for version 1. |
| `summary` | string | Paper abstract. |
| `title` | string | Paper title. |
| `updated` | date | Last update timestamp for this paper version. |

## Native endpoint

Through the native arXiv API, this operation is `GET /query` (base URL `https://export.arxiv.org/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-papers.md) for the provider-specific parameters and requirements.

