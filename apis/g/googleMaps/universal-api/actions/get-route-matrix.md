# Google Maps: Get Route Matrix



```
POST https://connect.mindcloud.co/v2/universal/apps/googleMaps/actions/get-route-matrix/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Google Maps `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/googleMaps/actions/get-route-matrix/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/googleMaps/actions/get-route-matrix/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `destinations[].longitude` | number | no |  |
| `destinations[].latitude` | number | no |  |
| `origins[].latitude` | number | no |  |
| `origins[].routeModifiers.avoidTolls` | boolean | no |  |
| `origins[]` | array | no |  |
| `origins[].longitude` | number | no |  |
| `origins[].routeModifiers.avoidHighways` | boolean | no |  |
| `destinations[]` | array | no |  |
| `origins[].routeModifiers` | object | no |  |
| `origins[].routeModifiers.avoidFerries` | boolean | no |  |
| `origins[].routeModifiers.avoidIndoor` | boolean | no |  |
| `routingPreference` | list | no | One of: `TRAFFIC_AWARE`, `TRAFFIC_AWARE_OPTIMAL`, `TRAFFIC_UNAWARE`. |
| `travelMode` | list | no | One of: `BICYCLE`, `DRIVE`, `TRANSIT`, `TWO_WHEELER`, `WALK`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "condition": "string",
      "destinationIndex": 1,
      "distanceMeters": 1,
      "duration": "string",
      "originIndex": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `condition` | string |  |
| `destinationIndex` | number |  |
| `distanceMeters` | number |  |
| `duration` | string |  |
| `originIndex` | number |  |

## Native endpoint

Through the native Google Maps API, this operation is `POST https://routes.googleapis.com/distanceMatrix/v2:computeRouteMatrix`. The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-route-matrix.md) for the provider-specific parameters and requirements.

