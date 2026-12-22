# Baremetrics: Show Plan Breakout

Retrieves metric breakdowns by plan from Baremetrics.

```
POST https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/show-plan-breakout/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Baremetrics `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/show-plan-breakout/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "startDate": "string",
    "endDate": "string",
    "metric": "mrr"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/baremetrics/actions/show-plan-breakout/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "startDate": "string",
      "endDate": "string",
      "metric": "mrr"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `startDate` | string | yes |  |
| `endDate` | string | yes |  |
| `metric` | string | yes | You can see a list of available metrics [here](available-metrics) Example: `mrr`. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Baremetrics API returns.

## Native endpoint

Through the native Baremetrics API, this operation is `GET /v1/metrics/:metric/plans` (base URL `https://sandbox.baremetrics.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/show-plan-breakout.md) for the provider-specific parameters and requirements.

