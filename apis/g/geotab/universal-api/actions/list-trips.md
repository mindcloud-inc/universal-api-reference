# Geotab: List Trips

Lists trips by device and date range, including distance in kilometers and Geotab trip idling duration.

```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-trips/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-trips/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "b123",
    "fromDate": "2026-11-01T00:00:00Z",
    "toDate": "2026-12-01T00:00:00Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-trips/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "b123",
      "fromDate": "2026-11-01T00:00:00Z",
      "toDate": "2026-12-01T00:00:00Z"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | Example: `b123`. |
| `fromDate` | date | yes | Example: `2026-11-01T00:00:00Z`. |
| `toDate` | date | yes | Example: `2026-12-01T00:00:00Z`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `resultsLimit` | number | no | Example: `100`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "afterHoursDistance": 1,
      "afterHoursDrivingDuration": "string",
      "afterHoursEnd": true,
      "afterHoursStart": true,
      "afterHoursStopDuration": "string",
      "averageSpeed": 1,
      "device": {
        "id": "string"
      },
      "distance": 1,
      "driver": "string",
      "drivingDuration": "string",
      "engineHours": 1,
      "id": "string",
      "idlingDuration": "string",
      "isRestricted": true,
      "isSeatBeltOff": true,
      "maximumSpeed": 1,
      "nextTripStart": "string",
      "odometer": 1,
      "speedRange1": 1,
      "speedRange1Duration": "string",
      "speedRange2": 1,
      "speedRange2Duration": "string",
      "speedRange3": 1,
      "speedRange3Duration": "string",
      "start": "string",
      "stop": "string",
      "stopDuration": "string",
      "stopPoint": {
        "x": 1,
        "y": 1
      },
      "version": "string",
      "workDistance": 1,
      "workDrivingDuration": "string",
      "workStopDuration": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `afterHoursDistance` | number |  |
| `afterHoursDrivingDuration` | string |  |
| `afterHoursEnd` | boolean |  |
| `afterHoursStart` | boolean |  |
| `afterHoursStopDuration` | string |  |
| `averageSpeed` | number |  |
| `device.id` | string |  |
| `distance` | number |  |
| `driver` | string |  |
| `drivingDuration` | string |  |
| `engineHours` | number |  |
| `id` | string |  |
| `idlingDuration` | string |  |
| `isRestricted` | boolean |  |
| `isSeatBeltOff` | boolean |  |
| `maximumSpeed` | number |  |
| `nextTripStart` | string |  |
| `odometer` | number |  |
| `speedRange1` | number |  |
| `speedRange1Duration` | string |  |
| `speedRange2` | number |  |
| `speedRange2Duration` | string |  |
| `speedRange3` | number |  |
| `speedRange3Duration` | string |  |
| `start` | string |  |
| `stop` | string |  |
| `stopDuration` | string |  |
| `stopPoint.x` | number |  |
| `stopPoint.y` | number |  |
| `version` | string |  |
| `workDistance` | number |  |
| `workDrivingDuration` | string |  |
| `workStopDuration` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST /` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-trips.md) for the provider-specific parameters and requirements.

