# Deep Infra: Get Deployment Stats



```
POST https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-deployment-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Deep Infra `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-deployment-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deployId": "string",
    "from": "2026-04-22T20:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/deepInfra/actions/get-deployment-stats/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deployId": "string",
      "from": "2026-04-22T20:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deployId` | string | yes | Dedicated deployment identifier from the deployment stats URL path. |
| `from` | string | yes | Start of stats period as a Unix timestamp or relative value such as now-1h. Example: `2026-04-22T20:00:00Z`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deploy_id": "string",
      "errors": 1,
      "from": "string",
      "latency_ms": 1,
      "requests": 1,
      "to": "string",
      "tokens": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deploy_id` | string | Deployment identifier. |
| `errors` | number | Error count during the stats window. |
| `from` | string | Stats start time. |
| `latency_ms` | number | Latency in milliseconds when returned. |
| `requests` | number | Request count during the stats window. |
| `to` | string | Stats end time when returned. |
| `tokens` | number | Token count during the stats window. |

## Native endpoint

Through the native Deep Infra API, this operation is `GET /deploy/:deploy_id/stats` (base URL `https://api.deepinfra.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-deployment-stats.md) for the provider-specific parameters and requirements.

