# Customer.io: Get Transactional Message Metrics

Retrieves metrics for a Customer.io transactional message.

```
POST https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-transactional-message-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Customer.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-transactional-message-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "transactionalId": "3"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/customerio/actions/get-transactional-message-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "transactionalId": "3"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `transactionalId` | number | yes | The identifier of your transactional message. Example: `3`. |
| `period` | list<string> | no | The unit of time for your report. One of: `days`, `hours`, `months`, `weeks`. Example: `days`. |
| `steps` | number | no | The number of periods you want to return. Example: `7`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "end": "2026-05-07T12:00:00.000Z",
      "metric": {},
      "res": "string",
      "start": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `end` | date | The end of the metrics range. |
| `metric` | object | Metric series arrays keyed by metric name. |
| `res` | string | The reporting resolution returned by Customer.io. |
| `start` | date | The beginning of the metrics range. |

## Native endpoint

Through the native Customer.io API, this operation is `GET /v1/transactional/:transactional_id/metrics` (base URL `https://api.customer.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transactional-message-metrics.md) for the provider-specific parameters and requirements.

