# RocketReach: Search Universal Companies

Finds companies in RocketReach Universal search.

```
POST https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-universal-companies/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a RocketReach `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-universal-companies/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketReach/actions/search-universal-companies/run', {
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
| `start` | number | no | Paginate through search results by returning results starting from this value, counting from 1. Default: `1`. Example: `1`. |
| `pageSize` | number | no | Maximum number of search results to return per page. Default: `100`. Example: `100`. |
| `orderBy` | string | no | Specifies the ordering of search results. Allowed values: relevance, popularity, score. Default: `relevance`. Example: `relevance`. |
| `query` | object | no | RocketReach universal company search filter object. Supply the exact documented filter keys inside this object. Example: `[object Object]`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native RocketReach API returns.

## Native endpoint

Through the native RocketReach API, this operation is `POST /universal/company/search` (base URL `https://api.rocketreach.co/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-universal-companies.md) for the provider-specific parameters and requirements.

