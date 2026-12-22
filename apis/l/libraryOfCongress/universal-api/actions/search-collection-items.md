# Library of Congress: Search Collection Items

Finds items in a Library of Congress collection.

```
POST https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-collection-items/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Library of Congress `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-collection-items/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "collectionSlug": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/libraryOfCongress/actions/search-collection-items/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "collectionSlug": "string"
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
| `collectionSlug` | string | yes | The kebab-case loc.gov collection slug, such as civil-war-maps or baseball-cards. |
| `query` | string | no | Full-text search query. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `facetFilters` | string | no | Facet filters such as subject or original format. |
| `attributes` | string | no | Comma-separated response sections to request. |
| `sortBy` | string | no | Sort order for search results. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Library of Congress API returns.

## Native endpoint

Through the native Library of Congress API, this operation is `GET /collections/{collectionSlug}/` (base URL `https://www.loc.gov`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/search-collection-items.md) for the provider-specific parameters and requirements.

