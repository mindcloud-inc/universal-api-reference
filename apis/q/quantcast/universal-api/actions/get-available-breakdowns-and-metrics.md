# Quantcast: Get Available Breakdowns And Metrics

Retrieves available breakdowns and metrics from Quantcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-available-breakdowns-and-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Quantcast `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-available-breakdowns-and-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": "9974296"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/quantcast/actions/get-available-breakdowns-and-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": "9974296"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | number | yes | Quantcast account ID to inspect. Default: `9974296`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableBreakdownsAndMetrics": {
        "breakdowns": {
          "name": "Ava Chen"
        },
        "metrics": {
          "name": "Ava Chen"
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableBreakdownsAndMetrics` | object | Breakdown and metric options available for a Quantcast account. |
| `availableBreakdownsAndMetrics.breakdowns` | array<object> | Available breakdown definitions. |
| `availableBreakdownsAndMetrics.breakdowns.name` | string | Breakdown display name. |
| `availableBreakdownsAndMetrics.metrics` | array<object> | Available metric definitions. |
| `availableBreakdownsAndMetrics.metrics.name` | string | Metric display name. |

## Native endpoint

Through the native Quantcast API, this operation is `GET /api/v2/graphql` (base URL `https://developers.quantcast.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-available-breakdowns-and-metrics.md) for the provider-specific parameters and requirements.

