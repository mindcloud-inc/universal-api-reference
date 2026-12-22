# Customer.io: Get Broadcast Metrics

Retrieves metrics for a Customer.io broadcast.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-broadcast-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-broadcast-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-broadcast-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcastId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `broadcastId` | number | yes | The numeric ID of the broadcast whose metrics you want to retrieve. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `period` | list<string> | no | Unit of time for the returned report. One of: `days`, `hours`, `months`, `weeks`. Default: `days`. |
| `steps` | number | no | Number of periods to include in the report. |
| `type` | list<string> | no | Limit metrics to one message type such as email, push, or in_app. One of: `email`, `in_app`, `push`, `slack`, `twilio`, `webhook`, `whatsapp`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "metric": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `metric` | object | Metric series arrays keyed by metric name. |

## Native endpoint

Through the native Customer.io API, this operation is `GET /v1/broadcasts/:broadcast_id/metrics` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-broadcast-metrics.md) for the provider-specific parameters and requirements.

