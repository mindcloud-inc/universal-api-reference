# Cirra MCP Tests - Do Not Delete: Pagination Page 0 Index



```
POST https://connect.mindcloud.co/v2/universal/apps/cirraMcpTests/actions/pagination-page-zero-index/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Cirra MCP Tests - Do Not Delete `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cirraMcpTests/actions/pagination-page-zero-index/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cirraMcpTests/actions/pagination-page-zero-index/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Cirra MCP Tests - Do Not Delete API returns.

## Native endpoint

Through the native Cirra MCP Tests - Do Not Delete API, this operation is `GET /pagination-t1-page-zero-index` (base URL `https://api.mindcloud.co/v1/internal/cirra/tests`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/pagination-page-zero-index.md) for the provider-specific parameters and requirements.

