# Federal Reserve Economic Data: List Series Updates

Retrieves series updates from Federal Reserve Economic Data.

```
POST https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-updates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Federal Reserve Economic Data `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-updates/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/federalReserveEconomicData/actions/list-series-updates/run', {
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

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `end_time` | string | no | End time for limiting results for a time range, formatted as YYYYMMDDHhmm. |
| `filter_value` | string | no | Limit results by geographic type of economic data series. |
| `start_time` | string | no | Start time for limiting results for a time range, formatted as YYYYMMDDHhmm. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "count": 1,
      "filter_value": "string",
      "filter_variable": "string",
      "limit": 1,
      "offset": 1,
      "order_by": "string",
      "realtime_end": "2026-05-07T12:00:00.000Z",
      "realtime_start": "2026-05-07T12:00:00.000Z",
      "seriess": [
        {
          "frequency": "string",
          "frequency_short": "string",
          "id": "string",
          "last_updated": "string",
          "notes": "string",
          "observation_end": "2026-05-07T12:00:00.000Z",
          "observation_start": "2026-05-07T12:00:00.000Z",
          "popularity": 1,
          "realtime_end": "2026-05-07T12:00:00.000Z",
          "realtime_start": "2026-05-07T12:00:00.000Z",
          "seasonal_adjustment": "string",
          "seasonal_adjustment_short": "string",
          "title": "string",
          "units": "string",
          "units_short": "string"
        }
      ],
      "sort_order": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `count` | number |  |
| `filter_value` | string |  |
| `filter_variable` | string |  |
| `limit` | number |  |
| `offset` | number |  |
| `order_by` | string |  |
| `realtime_end` | date |  |
| `realtime_start` | date |  |
| `seriess[].frequency` | string |  |
| `seriess[].frequency_short` | string |  |
| `seriess[].id` | string |  |
| `seriess[].last_updated` | string |  |
| `seriess[].notes` | string |  |
| `seriess[].observation_end` | date |  |
| `seriess[].observation_start` | date |  |
| `seriess[].popularity` | number |  |
| `seriess[].realtime_end` | date |  |
| `seriess[].realtime_start` | date |  |
| `seriess[].seasonal_adjustment` | string |  |
| `seriess[].seasonal_adjustment_short` | string |  |
| `seriess[].title` | string |  |
| `seriess[].units` | string |  |
| `seriess[].units_short` | string |  |
| `sort_order` | string |  |

## Native endpoint

Through the native Federal Reserve Economic Data API, this operation is `GET /fred/series/updates` (base URL `https://api.stlouisfed.org`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-series-updates.md) for the provider-specific parameters and requirements.

