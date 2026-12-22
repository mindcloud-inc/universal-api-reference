# Document360: Search Articles in Project Version



```
POST https://connect.mindcloud.co/v2/universal/apps/document360/actions/search-articles-in-project-version/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Document360 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/document360/actions/search-articles-in-project-version/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "projectVersionId": "string",
    "langCode": "string",
    "searchQuery": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/document360/actions/search-articles-in-project-version/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "projectVersionId": "string",
      "langCode": "string",
      "searchQuery": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `projectVersionId` | string | yes | The project version ID |
| `langCode` | string | yes | The language code |
| `searchQuery` | string | yes | The phrase to search for |
| `page` | number | no | Page number, zero-based |
| `hitsPerPage` | number | no | Number of hits per page |

## Response

```json
{
  "success": true,
  "data": [
    {
      "hits": [
        {}
      ],
      "hitsPerPage": 1,
      "nbHits": 1,
      "nbPages": 1,
      "page": 1,
      "processingTimeMS": 1,
      "query": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `hits` | array<object> |  |
| `hitsPerPage` | number |  |
| `nbHits` | number |  |
| `nbPages` | number |  |
| `page` | number |  |
| `processingTimeMS` | number |  |
| `query` | string |  |

## Native endpoint

Through the native Document360 API, this operation is `GET /v2/ProjectVersions/:projectVersionId/:langCode` (base URL `https://apihub.document360.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-articles-in-project-version.md) for the provider-specific parameters and requirements.

