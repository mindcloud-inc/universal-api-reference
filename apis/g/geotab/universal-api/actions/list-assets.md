# Geotab: List Assets



```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-assets/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-assets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/list-assets/run', {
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
| `search` | object | no | Optional DeviceSearch object. Supports fields such as id, deviceIds, name, serialNumber, vehicleIdentificationNumber, licensePlate, groups, fromDate, and toDate. |
| `resultsLimit` | number | no | Maximum assets to return. Device Get supports up to 5,000 results. |
| `sort` | object | no | Optional MyGeotab sort object. Device supports sorting by id or name. |
| `propertySelector` | object | no | Optional property selector used to include or exclude Device fields. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accelerationWarningThreshold": 1,
      "accelerometerThresholdWarningFactor": 1,
      "activeFrom": "string",
      "activeTo": "string",
      "auxWarningSpeed": [
        1
      ],
      "brakingWarningThreshold": 1,
      "comment": "string",
      "corneringWarningThreshold": 1,
      "deviceFlags": {
        "activeFeatures": [
          "string"
        ],
        "isActiveTrackingAllowed": true,
        "isContinuousConnectAllowed": true,
        "isEngineAllowed": true,
        "isGarminAllowed": true,
        "isHOSAllowed": true,
        "isIridiumAllowed": true,
        "isOdometerAllowed": true,
        "isTripDetailAllowed": true,
        "isUIAllowed": true,
        "isVINAllowed": true
      },
      "devicePlanBillingInfo": [
        {
          "billingLevel": 1,
          "devicePlanName": "Ava Chen"
        }
      ],
      "devicePlans": [
        "string"
      ],
      "deviceType": "string",
      "disableBuzzer": true,
      "enableAuxWarning": [
        true
      ],
      "enableBeepOnDangerousDriving": true,
      "enableBeepOnIdle": true,
      "enableBeepOnRpm": true,
      "enableControlExternalRelay": true,
      "enableMustReprogram": true,
      "enableSpeedWarning": true,
      "engineHourOffset": 1,
      "engineType": "string",
      "engineVehicleIdentificationNumber": "string",
      "ensureHotStart": true,
      "externalDeviceShutDownDelay": 1,
      "forceActiveTracking": true,
      "fuelTankCapacity": 1,
      "goTalkLanguage": "string",
      "gpsOffDelay": 1,
      "groups": [
        {
          "id": "string"
        }
      ],
      "id": "string",
      "idleMinutes": 1,
      "ignoreDownloadsUntil": "string",
      "immobilizeArming": 1,
      "immobilizeUnit": true,
      "isActiveTrackingEnabled": true,
      "isAuxIgnTrigger": [
        true
      ],
      "isAuxInverted": [
        true
      ],
      "isContinuousConnectEnabled": true,
      "isDriverSeatbeltWarningOn": true,
      "isIoxConnectionEnabled": true,
      "isPassengerSeatbeltWarningOn": true,
      "isReverseDetectOn": true,
      "isSpeedIndicator": true,
      "licensePlate": "string",
      "licenseState": "string",
      "listenOnlyModeReason": "string",
      "major": 1,
      "maxSecondsBetweenLogs": 1,
      "minAccidentSpeed": 1,
      "minor": 1,
      "name": "Ava Chen",
      "obdAlertEnabled": true,
      "odometerFactor": 1,
      "odometerOffset": 1,
      "parameterVersion": 1,
      "parameterVersionOnDevice": 1,
      "pinDevice": true,
      "productId": 1,
      "rpmValue": 1,
      "seatbeltWarningSpeed": 1,
      "serialNumber": "string",
      "speedingOff": 1,
      "speedingOn": 1,
      "supportsEngineHours": true,
      "timeToDownload": "string",
      "timeZoneId": "string",
      "vehicleIdentificationNumber": "string",
      "vinInfoVehicleType": 1,
      "workTime": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accelerationWarningThreshold` | number |  |
| `accelerometerThresholdWarningFactor` | number |  |
| `activeFrom` | string |  |
| `activeTo` | string |  |
| `auxWarningSpeed[]` | number |  |
| `brakingWarningThreshold` | number |  |
| `comment` | string |  |
| `corneringWarningThreshold` | number |  |
| `deviceFlags.activeFeatures[]` | string |  |
| `deviceFlags.isActiveTrackingAllowed` | boolean |  |
| `deviceFlags.isContinuousConnectAllowed` | boolean |  |
| `deviceFlags.isEngineAllowed` | boolean |  |
| `deviceFlags.isGarminAllowed` | boolean |  |
| `deviceFlags.isHOSAllowed` | boolean |  |
| `deviceFlags.isIridiumAllowed` | boolean |  |
| `deviceFlags.isOdometerAllowed` | boolean |  |
| `deviceFlags.isTripDetailAllowed` | boolean |  |
| `deviceFlags.isUIAllowed` | boolean |  |
| `deviceFlags.isVINAllowed` | boolean |  |
| `devicePlanBillingInfo[].billingLevel` | number |  |
| `devicePlanBillingInfo[].devicePlanName` | string |  |
| `devicePlans[]` | string |  |
| `deviceType` | string |  |
| `disableBuzzer` | boolean |  |
| `enableAuxWarning[]` | boolean |  |
| `enableBeepOnDangerousDriving` | boolean |  |
| `enableBeepOnIdle` | boolean |  |
| `enableBeepOnRpm` | boolean |  |
| `enableControlExternalRelay` | boolean |  |
| `enableMustReprogram` | boolean |  |
| `enableSpeedWarning` | boolean |  |
| `engineHourOffset` | number |  |
| `engineType` | string |  |
| `engineVehicleIdentificationNumber` | string |  |
| `ensureHotStart` | boolean |  |
| `externalDeviceShutDownDelay` | number |  |
| `forceActiveTracking` | boolean |  |
| `fuelTankCapacity` | number |  |
| `goTalkLanguage` | string |  |
| `gpsOffDelay` | number |  |
| `groups[].id` | string |  |
| `id` | string |  |
| `idleMinutes` | number |  |
| `ignoreDownloadsUntil` | string |  |
| `immobilizeArming` | number |  |
| `immobilizeUnit` | boolean |  |
| `isActiveTrackingEnabled` | boolean |  |
| `isAuxIgnTrigger[]` | boolean |  |
| `isAuxInverted[]` | boolean |  |
| `isContinuousConnectEnabled` | boolean |  |
| `isDriverSeatbeltWarningOn` | boolean |  |
| `isIoxConnectionEnabled` | boolean |  |
| `isPassengerSeatbeltWarningOn` | boolean |  |
| `isReverseDetectOn` | boolean |  |
| `isSpeedIndicator` | boolean |  |
| `licensePlate` | string |  |
| `licenseState` | string |  |
| `listenOnlyModeReason` | string |  |
| `major` | number |  |
| `maxSecondsBetweenLogs` | number |  |
| `minAccidentSpeed` | number |  |
| `minor` | number |  |
| `name` | string |  |
| `obdAlertEnabled` | boolean |  |
| `odometerFactor` | number |  |
| `odometerOffset` | number |  |
| `parameterVersion` | number |  |
| `parameterVersionOnDevice` | number |  |
| `pinDevice` | boolean |  |
| `productId` | number |  |
| `rpmValue` | number |  |
| `seatbeltWarningSpeed` | number |  |
| `serialNumber` | string |  |
| `speedingOff` | number |  |
| `speedingOn` | number |  |
| `supportsEngineHours` | boolean |  |
| `timeToDownload` | string |  |
| `timeZoneId` | string |  |
| `vehicleIdentificationNumber` | string |  |
| `vinInfoVehicleType` | number |  |
| `workTime` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-assets.md) for the provider-specific parameters and requirements.

