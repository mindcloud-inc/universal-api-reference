# Finnish Railway Traffic: List timetable periods

Retrieves timetable periods from Finnish Railway Traffic.

```
POST https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-timetable-periods/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Finnish Railway Traffic `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-timetable-periods/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/finnishRailwayTraffic/actions/list-timetable-periods/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "changeDates": [
        {}
      ],
      "effectiveFrom": "2026-05-07T12:00:00.000Z",
      "effectiveTo": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `changeDates` | array<object> |  |
| `effectiveFrom` | date |  |
| `effectiveTo` | date |  |
| `id` | number |  |
| `name` | string |  |

## Native endpoint

Through the native Finnish Railway Traffic API, this operation is `GET /api/v1/metadata/time-table-periods` (base URL `https://rata.digitraffic.fi`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-timetable-periods.md) for the provider-specific parameters and requirements.

