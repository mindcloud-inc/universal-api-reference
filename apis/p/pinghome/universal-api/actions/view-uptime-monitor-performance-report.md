# Pinghome: View Uptime Monitor Performance Report

Retrieves an uptime monitor performance report from Pinghome.

```
POST https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/view-uptime-monitor-performance-report/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pinghome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/view-uptime-monitor-performance-report/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/view-uptime-monitor-performance-report/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | string | yes | The unique ID of the resource for which statistics are being retrieved. |
| `startDate` | string | no | Specifies the start date for retrieving statistics if needed. |
| `endDate` | string | no | Specifies the end date for retrieving statistics if needed. |
| `interval` | string | no | The aggregation interval for the report. |
| `limit` | number | no | The maximum number of data points to return. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native Pinghome API returns.

## Native endpoint

Through the native Pinghome API, this operation is `GET /statistic-query/v1/resource/:id/statistic` (base URL `https://api.pinghome.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/view-uptime-monitor-performance-report.md) for the provider-specific parameters and requirements.

