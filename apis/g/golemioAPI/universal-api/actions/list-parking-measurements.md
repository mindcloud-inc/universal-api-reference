# Golemio API: List Parking Measurements

Finds parking measurements in the Golemio API.

```
POST https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-parking-measurements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Golemio API `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-parking-measurements/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/golemioAPI/actions/list-parking-measurements/run', {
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
      "closedSpotNumber": 1,
      "freeSpotNumber": 1,
      "hasFreeSpots": true,
      "lastUpdated": "2026-05-07T12:00:00.000Z",
      "occupiedSpotNumber": 1,
      "parkingId": "string",
      "primarySource": "string",
      "primarySourceId": "string",
      "totalSpotNumber": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `closedSpotNumber` | number | Closed spaces. |
| `freeSpotNumber` | number | Available spaces. |
| `hasFreeSpots` | boolean | Whether free-spot data is available. |
| `lastUpdated` | date | Measurement update time. |
| `occupiedSpotNumber` | number | Occupied spaces. |
| `parkingId` | string | Parking location identifier. |
| `primarySource` | string | Source system for the measurement. |
| `primarySourceId` | string | Source-specific parking identifier. |
| `totalSpotNumber` | number | Total number of parking spaces. |

## Native endpoint

Through the native Golemio API API, this operation is `GET /v3/parking-measurements` (base URL `https://api.golemio.cz`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-parking-measurements.md) for the provider-specific parameters and requirements.

