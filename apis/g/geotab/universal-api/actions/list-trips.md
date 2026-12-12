# Geotab: List Trips

Lists trips by device and date range, including distance in kilometers and Geotab trip idling duration.

```
GET https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-trips
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a Geotab `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-trips?connectionId=$CONNECTION_ID&deviceId=b123&fromDate=2026-11-01T00%3A00%3A00Z&toDate=2026-12-01T00%3A00%3A00Z" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  "deviceId": "b123",
  "fromDate": "2026-11-01T00:00:00Z",
  "toDate": "2026-12-01T00:00:00Z"
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/geotab/latest/actions/list-trips?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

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

