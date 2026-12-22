# Agent700: List Alignment Data Key-Value Pairs by Pattern



```
POST https://connect.mindcloud.co/v2/universal/apps/agent700/actions/list-alignment-data-key-value-pairs-by-pattern/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Agent700 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/agent700/actions/list-alignment-data-key-value-pairs-by-pattern/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/agent700/actions/list-alignment-data-key-value-pairs-by-pattern/run', {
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



## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Agent700 API returns.

## Native endpoint

Through the native Agent700 API, this operation is `GET /alignment-data/list-kv-by-pattern` (base URL `https://api.agent700.ai/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-alignment-data-key-value-pairs-by-pattern.md) for the provider-specific parameters and requirements.

