# Deep Infra: Get Live Metrics



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-live-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-live-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-live-metrics/run', {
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

```json
{
  "success": true,
  "data": [
    {
      "requestsPerSecond": 1,
      "timeToFirstToken": 1,
      "tokensPerSecond": 1,
      "totalTflops": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `requestsPerSecond` | number | Current requests served per second. |
| `timeToFirstToken` | number | Current average time to first token. |
| `tokensPerSecond` | number | Current tokens served per second. |
| `totalTflops` | number | Current total TFLOPS reported by DeepInfra. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /v1/metrics/live` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-live-metrics.md) for the provider-specific parameters and requirements.

