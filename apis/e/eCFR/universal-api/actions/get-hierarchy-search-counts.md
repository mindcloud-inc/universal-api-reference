# eCFR: Get Hierarchy Search Counts

Retrieves search result counts by hierarchy from eCFR.

```
POST https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-hierarchy-search-counts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a eCFR `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-hierarchy-search-counts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/eCFR/actions/get-hierarchy-search-counts/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query text for hierarchy counts. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "children": [
        {}
      ],
      "count": {},
      "max_score": 1,
      "shown_count": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `children` | array<object> | Hierarchical count buckets. |
| `count` | object | Total hierarchy search count information. |
| `max_score` | number | Maximum search score. |
| `shown_count` | number | Number of shown hierarchy records. |

## Native endpoint

Through the native eCFR API, this operation is `GET /api/search/v1/counts/hierarchy` (base URL `https://www.ecfr.gov`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-hierarchy-search-counts.md) for the provider-specific parameters and requirements.

