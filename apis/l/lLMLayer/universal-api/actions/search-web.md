# LLMLayer: Search Web

Searches the web in LLMLayer for raw results.

```
POST https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a LLMLayer `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "query": "Search query"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lLMLayer/actions/search-web/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "query": "Search query"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `query` | string | yes | Search query to run against the web. Example: `Search query`. |
| `searchType` | string | no | Choose which LLMLayer search index to query. One of: `0`, `1`, `2`, `3`, `4`, `5`. Example: `Select search type`. |
| `location` | string | no | Optional location hint for localized results. Example: `us`. |
| `recency` | string | no | Optional recency filter for time-sensitive search types. One of: `0`, `1`, `2`, `3`, `4`. Example: `Select recency`. |
| `domainFilter` | string | no | Optional include/exclude domain list. Accepts multiple values as an array. Example: `example.com,-reddit.com`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "cost": 1,
      "results": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `cost` | number | Request cost charged by LLMLayer for this search. |
| `results` | array<object> | Raw LLMLayer search results returned for the query. |

## Native endpoint

Through the native LLMLayer API, this operation is `POST /api/v2/web_search` (base URL `https://api.llmlayer.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-web.md) for the provider-specific parameters and requirements.

