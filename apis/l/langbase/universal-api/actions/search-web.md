# Langbase: Search Web



```
POST https://connect.mindcloud.co/v2/universal/apps/langbase/actions/search-web/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Langbase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/langbase/actions/search-web/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "webSearchKey": "string",
    "query": "string",
    "service": "0"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/langbase/actions/search-web/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "webSearchKey": "string",
      "query": "string",
      "service": "0"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `webSearchKey` | string | yes | Langbase web search key for the `LB-WEB-SEARCH-KEY` request header. |
| `query` | string | yes | Search query to run. |
| `service` | list | yes | Web search provider service. One of: `0`. |
| `totalResults` | number | no | Maximum number of search results to return. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Langbase API returns.

## Native endpoint

Through the native Langbase API, this operation is `POST v1/tools/web-search` (base URL `https://api.langbase.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-web.md) for the provider-specific parameters and requirements.

