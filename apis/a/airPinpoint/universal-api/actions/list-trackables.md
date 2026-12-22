# AirPinpoint: List Trackables

Retrieves trackable devices linked to AirPinpoint.

```
POST https://connect.mindcloud.co/v2/universal/apps/airPinpoint/actions/list-trackables/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a AirPinpoint `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/airPinpoint/actions/list-trackables/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/airPinpoint/actions/list-trackables/run', {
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
| `limit` | number | no |  |
| `skip` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "batteryInfo": {
        "batteryMonths": 1,
        "batteryPercentage": 1,
        "estimatedDaysRemaining": 1,
        "lastBatteryReset": "2026-05-07T12:00:00.000Z"
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "enabled": true,
      "id": "string",
      "lastKnownLocation": {
        "altitude": 1,
        "batteryLevel": 1,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "deletedAt": "2026-05-07T12:00:00.000Z",
        "horizontalAccuracy": 1,
        "id": "string",
        "isInaccurate": true,
        "isOld": true,
        "latitude": 1,
        "longitude": 1,
        "timestamp": "2026-05-07T12:00:00.000Z",
        "trackableId": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z",
        "verticalAccuracy": 1
      },
      "model": "string",
      "name": "Ava Chen",
      "pairedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `batteryInfo.batteryMonths` | number |  |
| `batteryInfo.batteryPercentage` | number |  |
| `batteryInfo.estimatedDaysRemaining` | number |  |
| `batteryInfo.lastBatteryReset` | date |  |
| `createdAt` | date |  |
| `enabled` | boolean |  |
| `id` | string |  |
| `lastKnownLocation.altitude` | number |  |
| `lastKnownLocation.batteryLevel` | number |  |
| `lastKnownLocation.createdAt` | date |  |
| `lastKnownLocation.deletedAt` | date |  |
| `lastKnownLocation.horizontalAccuracy` | number |  |
| `lastKnownLocation.id` | string |  |
| `lastKnownLocation.isInaccurate` | boolean |  |
| `lastKnownLocation.isOld` | boolean |  |
| `lastKnownLocation.latitude` | number |  |
| `lastKnownLocation.longitude` | number |  |
| `lastKnownLocation.timestamp` | date |  |
| `lastKnownLocation.trackableId` | string |  |
| `lastKnownLocation.updatedAt` | date |  |
| `lastKnownLocation.verticalAccuracy` | number |  |
| `model` | string |  |
| `name` | string |  |
| `pairedAt` | date |  |

## Native endpoint

Through the native AirPinpoint API, this operation is `GET /trackables` (base URL `https://api.airpinpoint.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-trackables.md) for the provider-specific parameters and requirements.

