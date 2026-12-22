# Backendless: Compare And Set Counter

Updates a counter conditionally in Backendless.

```
POST https://connect.mindcloud.co/v2/universal/apps/backendless/actions/compare-and-set-counter/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Backendless `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/backendless/actions/compare-and-set-counter/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/backendless/actions/compare-and-set-counter/run', {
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

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Backendless API returns.

## Native endpoint

Through the native Backendless API, this operation is `PUT /{{credentials.applicationId}}/{{credentials.apiKey}}/counters/{counterName}/get/compareandset` (base URL `{{credentials.apiUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/compare-and-set-counter.md) for the provider-specific parameters and requirements.

