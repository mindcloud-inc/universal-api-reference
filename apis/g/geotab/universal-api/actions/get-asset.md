# Geotab: Get Asset



```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "typeName": "Device",
    "search.id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "typeName": "Device",
      "search.id": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `typeName` | string | yes | Default: `Device`. |
| `search` | object | no |  |
| `search.id` | string | yes | The opaque MyGeotab Device ID. |
| `propertySelector` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "activeFrom": "string",
      "activeTo": "string",
      "comment": "string",
      "communicationThresholdIntervalMoving": 1,
      "communicationThresholdIntervalStationary": 1,
      "deviceType": "string",
      "engineHourOffset": 1,
      "engineVehicleIdentificationNumber": "string",
      "groups": [
        {
          "id": "string"
        }
      ],
      "id": "string",
      "ignoreDownloadsUntil": "string",
      "licensePlate": "string",
      "licenseState": "string",
      "maxSecondsBetweenLogs": 1,
      "name": "Ava Chen",
      "odometerFactor": 1,
      "odometerOffset": 1,
      "pinDevice": true,
      "productId": 1,
      "serialNumber": "string",
      "supportsEngineHours": true,
      "timeToDownload": "string",
      "timeZoneId": "string",
      "vehicleIdentificationNumber": "string",
      "workTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activeFrom` | string |  |
| `activeTo` | string |  |
| `comment` | string |  |
| `communicationThresholdIntervalMoving` | number |  |
| `communicationThresholdIntervalStationary` | number |  |
| `deviceType` | string |  |
| `engineHourOffset` | number |  |
| `engineVehicleIdentificationNumber` | string |  |
| `groups[].id` | string |  |
| `id` | string |  |
| `ignoreDownloadsUntil` | string |  |
| `licensePlate` | string |  |
| `licenseState` | string |  |
| `maxSecondsBetweenLogs` | number |  |
| `name` | string |  |
| `odometerFactor` | number |  |
| `odometerOffset` | number |  |
| `pinDevice` | boolean |  |
| `productId` | number |  |
| `serialNumber` | string |  |
| `supportsEngineHours` | boolean |  |
| `timeToDownload` | string |  |
| `timeZoneId` | string |  |
| `vehicleIdentificationNumber` | string |  |
| `workTime` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset.md) for the provider-specific parameters and requirements.

