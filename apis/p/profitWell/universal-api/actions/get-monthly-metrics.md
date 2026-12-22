# ProfitWell: Get Monthly Metrics

Retrieves monthly metrics from ProfitWell.

```
POST https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/get-monthly-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ProfitWell `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/get-monthly-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/profitWell/actions/get-monthly-metrics/run', {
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
| `planId` | string | no | Optionally only return the metrics for this plan ID. |
| `metrics` | string | no | Optional comma-separated list of metrics trends to return. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object | Metrics trend data keyed by metric name, where each value is an array of {date, value} records. |

## Native endpoint

Through the native ProfitWell API, this operation is `GET /v2/metrics/monthly` (base URL `https://api.profitwell.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-monthly-metrics.md) for the provider-specific parameters and requirements.

