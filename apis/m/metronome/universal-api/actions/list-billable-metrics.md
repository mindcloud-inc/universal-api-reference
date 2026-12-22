# Metronome: List Billable Metrics

Retrieves billable metrics from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-billable-metrics/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-billable-metrics/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/list-billable-metrics/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `includeArchived` | boolean | no | Include archived billable metrics in the response. |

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

Through the native Metronome API, this operation is `GET /v1/billable-metrics` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-billable-metrics.md) for the provider-specific parameters and requirements.

