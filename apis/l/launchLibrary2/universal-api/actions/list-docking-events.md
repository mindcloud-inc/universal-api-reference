# Launch Library 2: List Docking Events



```
POST https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-docking-events/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Launch Library 2 `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-docking-events/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/launchLibrary2/actions/list-docking-events/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "departure": "2026-05-07T12:00:00.000Z",
      "docking": "2026-05-07T12:00:00.000Z",
      "docking_location": {
        "name": "Ava Chen"
      },
      "flight_vehicle_chaser": {
        "spacecraft": {
          "name": "Ava Chen"
        }
      },
      "flight_vehicle_target": {
        "spacecraft": {
          "name": "Ava Chen"
        }
      },
      "id": 1,
      "space_station_target": {
        "name": "Ava Chen"
      },
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `departure` | date |  |
| `docking` | date |  |
| `docking_location.name` | string |  |
| `flight_vehicle_chaser.spacecraft.name` | string |  |
| `flight_vehicle_target.spacecraft.name` | string |  |
| `id` | number |  |
| `space_station_target.name` | string |  |
| `url` | string |  |

## Native endpoint

Through the native Launch Library 2 API, this operation is `GET docking_events/` (base URL `https://ll.thespacedevs.com/2.3.0/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-docking-events.md) for the provider-specific parameters and requirements.

