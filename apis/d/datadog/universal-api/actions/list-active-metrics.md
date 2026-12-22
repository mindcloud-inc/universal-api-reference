# Datadog: List Active Metrics

Retrieves active metrics from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-active-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-active-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/list-active-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | number | yes | Seconds since the Unix epoch. |
| `host` | string | no | Hostname for filtering the metrics returned. |
| `tagFilter` | string | no | Filter metrics using tag expressions. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "from": "string",
      "metrics": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from` | string | Unix epoch lower bound used for the metric search. |
| `metrics` | array<string> | Metric names active in the time window. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/metrics` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-metrics.md) for the provider-specific parameters and requirements.

