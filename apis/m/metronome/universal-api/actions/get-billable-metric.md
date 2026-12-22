# Metronome: Get Billable Metric

Retrieves a billable metric from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-billable-metric/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-billable-metric/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "billableMetricId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-billable-metric/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "billableMetricId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `billableMetricId` | string | yes | The billable metric ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "aggregation_key": "string",
      "aggregation_type": "string",
      "event_type_filter": {
        "in_values": [
          "string"
        ]
      },
      "group_keys[]": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "property_filters": [
        {
          "exists": true,
          "name": "Ava Chen"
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
| `aggregation_key` | string |  |
| `aggregation_type` | string |  |
| `event_type_filter.in_values[]` | string |  |
| `group_keys[][]` | string |  |
| `id` | string |  |
| `name` | string |  |
| `property_filters[].exists` | boolean |  |
| `property_filters[].name` | string |  |

## Native endpoint

Through the native Metronome API, this operation is `GET /v1/billable-metrics/:billable_metric_id` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-billable-metric.md) for the provider-specific parameters and requirements.

