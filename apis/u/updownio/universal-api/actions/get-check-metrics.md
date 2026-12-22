# updown.io: Get Check Metrics

Retrieves detailed check metrics from updown.io.

```
POST https://connect.mindcloud.co/v2/universal/apps/updownio/actions/get-check-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a updown.io `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/updownio/actions/get-check-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "token": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/updownio/actions/get-check-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "token": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | date | no | Start time for the metrics window. |
| `group` | list | no | Group data by time or host. One of: `host`, `time`. |
| `to` | date | no | End time for the metrics window. |
| `token` | string | yes | The check unique token. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "apdex": 1,
      "requests": {},
      "timings": {},
      "uptime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `apdex` | number | APDEX score over the metrics window. |
| `requests` | object | Request volume and latency-bucket metrics. |
| `timings` | object | Timing breakdown metrics. |
| `uptime` | number | Uptime percentage over the metrics window. |

## Native endpoint

Through the native updown.io API, this operation is `GET /checks/:token/metrics` (base URL `https://updown.io/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-check-metrics.md) for the provider-specific parameters and requirements.

