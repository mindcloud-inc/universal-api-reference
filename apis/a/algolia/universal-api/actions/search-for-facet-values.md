# Algolia: Search for Facet Values

Searches facet values in an Algolia index.

```
POST https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-facet-values/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Algolia `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-facet-values/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "indexName": "Ava Chen",
    "facetName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/algolia/actions/search-for-facet-values/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "indexName": "Ava Chen",
      "facetName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `indexName` | string | yes | The name of the Algolia index. |
| `facetName` | string | yes | The searchable facet attribute to query. |
| `facetQuery` | string | no | Text to search inside the facet values. |
| `maxFacetHits` | number | no | Maximum number of facet values to return. Default: `10`. |
| `params` | string | no | URL-encoded search parameters to apply while searching facet values. Example: `hitsPerPage=5`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "exhaustiveFacetsCount": true,
      "facetHits": [
        {}
      ],
      "processingTimeMS": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `exhaustiveFacetsCount` | boolean |  |
| `facetHits` | array<object> |  |
| `processingTimeMS` | number |  |

## Native endpoint

Through the native Algolia API, this operation is `POST /1/indexes/:indexName/facets/:facetName/query` (base URL `https://{{credentials.applicationId}}.algolia.net`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-for-facet-values.md) for the provider-specific parameters and requirements.

