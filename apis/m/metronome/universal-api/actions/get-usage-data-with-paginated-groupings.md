# Metronome: Get Usage Data With Paginated Groupings

Retrieves paginated grouped usage data from Metronome.

```
POST https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-usage-data-with-paginated-groupings/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Metronome `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-usage-data-with-paginated-groupings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": "string",
    "billableMetricId": "string",
    "windowSize": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/metronome/actions/get-usage-data-with-paginated-groupings/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": "string",
      "billableMetricId": "string",
      "windowSize": "string"
    },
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
| `customerId` | string | yes | The customer ID. |
| `billableMetricId` | string | yes | The billable metric ID. |
| `windowSize` | string | yes | Aggregation window size. |
| `startingOn` | string | no |  |
| `endingBefore` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "ending_before": "2026-05-07T12:00:00.000Z",
      "group_key": "string",
      "group_value": "string",
      "starting_on": "2026-05-07T12:00:00.000Z",
      "value": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `ending_before` | date |  |
| `group_key` | string |  |
| `group_value` | string |  |
| `starting_on` | date |  |
| `value` | number |  |

## Native endpoint

Through the native Metronome API, this operation is `POST /v1/usage/groups` (base URL `https://api.metronome.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-usage-data-with-paginated-groupings.md) for the provider-specific parameters and requirements.

