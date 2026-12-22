# Where the ISS at: Get Satellite Positions



```
POST https://connect.mindcloud.co/v2/universal/apps/whereTheISSAt/actions/get-satellite-positions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Where the ISS at `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/whereTheISSAt/actions/get-satellite-positions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "satelliteId": 1,
    "timestamps": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/whereTheISSAt/actions/get-satellite-positions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "satelliteId": 1,
      "timestamps": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `satelliteId` | number | yes | NORAD catalog ID; use 25544 for the International Space Station. |
| `timestamps` | string | yes | Required comma-delimited Unix timestamps, up to 10 values. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `units` | string | no | Optional distance and velocity units: miles or kilometers; provider defaults to kilometers. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "altitude": 1,
      "daynum": 1,
      "footprint": 1,
      "id": 1,
      "latitude": 1,
      "longitude": 1,
      "name": "Ava Chen",
      "solar_lat": 1,
      "solar_lon": 1,
      "timestamp": 1,
      "units": "string",
      "velocity": 1,
      "visibility": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `altitude` | number | Altitude in the requested units. |
| `daynum` | number | Julian day number. |
| `footprint` | number | Ground footprint in the requested units. |
| `id` | number | NORAD catalog ID. |
| `latitude` | number | Latitude in decimal degrees. |
| `longitude` | number | Longitude in decimal degrees. |
| `name` | string | Satellite name. |
| `solar_lat` | number | Solar latitude. |
| `solar_lon` | number | Solar longitude. |
| `timestamp` | number | Unix timestamp for the position. |
| `units` | string | Units used for altitude, velocity, and footprint. |
| `velocity` | number | Velocity in the requested units. |
| `visibility` | string | Current visibility state. |

## Native endpoint

Through the native Where the ISS at API, this operation is `GET /satellites/:satelliteId/positions` (base URL `https://api.wheretheiss.at/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-satellite-positions.md) for the provider-specific parameters and requirements.

