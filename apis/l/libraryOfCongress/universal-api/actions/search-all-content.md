# Library of Congress: Search All Content

Finds content across Library of Congress by keyword.

```
POST https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-all-content/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Library of Congress `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-all-content/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-all-content/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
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
| `query` | string | yes | Keyword search across loc.gov metadata and available full text. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `facetFilters` | string | no | Optional loc.gov facet filters such as location:ohio or original-format:periodical\|subject:wildlife. |
| `attributes` | string | no | Optional response attributes to return, for example results, facets, or pagination. |
| `sortBy` | string | no | Optional sort field such as date, date_desc, title_s, or shelf_id. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Library of Congress API returns.

## Native endpoint

Through the native Library of Congress API, this operation is `GET /search/` (base URL `https://www.loc.gov`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-all-content.md) for the provider-specific parameters and requirements.

