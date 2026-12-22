# Daytona: Get Sandbox Metrics

Retrieves sandbox metrics from Daytona.

```
POST https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Daytona `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sandboxId": "string",
    "from": "2026-05-07T12:00:00.000Z",
    "to": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/daytona/actions/get-sandbox-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sandboxId": "string",
      "from": "2026-05-07T12:00:00.000Z",
      "to": "2026-05-07T12:00:00.000Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `sandboxId` | string | yes | ID of the sandbox. |
| `from` | date | yes | Start of time range (ISO 8601). |
| `to` | date | yes | End of time range (ISO 8601). |
| `metricNames[]` | array<string> | no | Filter by metric names. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "series": [
        {
          "dataPoints": [
            {
              "timestamp": "2026-05-07T12:00:00.000Z",
              "value": 1
            }
          ],
          "metricName": "Ava Chen"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `series` | array<object> | List of metric series. |
| `series[].dataPoints` | array<object> | Data points for this metric. |
| `series[].dataPoints[].timestamp` | date | Timestamp of the data point. |
| `series[].dataPoints[].value` | number | Value at this timestamp. |
| `series[].metricName` | string | Name of the metric. |

## Native endpoint

Through the native Daytona API, this operation is `GET /sandbox/[:sandboxId]/telemetry/metrics` (base URL `https://app.daytona.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sandbox-metrics.md) for the provider-specific parameters and requirements.

