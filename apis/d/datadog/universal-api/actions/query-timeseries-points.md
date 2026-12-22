# Datadog: Query Timeseries Points

Retrieves timeseries points from Datadog.

```
POST https://connect.mindcloud.co/v2/universal/apps/datadog/actions/query-timeseries-points/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Datadog `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/datadog/actions/query-timeseries-points/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "from": 1,
    "to": 1,
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/datadog/actions/query-timeseries-points/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "from": 1,
      "to": 1,
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `from` | number | yes | Start of the queried time period in epoch seconds. |
| `to` | number | yes | End of the queried time period in epoch seconds. |
| `query` | string | yes | Metrics query string. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "from_date": 1,
      "group_by": [
        "string"
      ],
      "message": "string",
      "query": "string",
      "res_type": "string",
      "resp_version": 1,
      "series": [
        {}
      ],
      "status": "string",
      "times": [
        1
      ],
      "to_date": 1,
      "values": [
        1
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `from_date` | number | Start timestamp returned by the query response. |
| `group_by` | array<string> | Grouping dimensions used by the query. |
| `message` | string | Provider response message. |
| `query` | string | Query that was executed. |
| `res_type` | string | Result type returned by Datadog. |
| `resp_version` | number | Response format version. |
| `series` | array<object> | Series returned by the query. |
| `status` | string | Status of the query response. |
| `times` | array<number> | Returned timestamps. |
| `to_date` | number | End timestamp returned by the query response. |
| `values` | array<number> | Returned aggregated values. |

## Native endpoint

Through the native Datadog API, this operation is `GET /api/v1/query` (base URL `https://api.us5.datadoghq.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/query-timeseries-points.md) for the provider-specific parameters and requirements.

