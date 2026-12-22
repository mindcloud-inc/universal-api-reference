# Geotab: Get Asset Feed



```
POST https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-feed/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Geotab `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-feed/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/geotab/actions/get-asset-feed/run', {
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
| `fromVersion` | string | no | Last version returned by a previous feed call. Omit on the first call to obtain the current toVersion. |
| `resultsLimit` | number | no | Maximum number of Device changes to return, up to 5,000. |
| `propertySelector` | object | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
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
      "toVersion": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data[].accelerationWarningThreshold` | number |  |
| `data[].accelerometerThresholdWarningFactor` | number |  |
| `data[].activeFrom` | string |  |
| `data[].activeTo` | string |  |
| `data[].auxWarningSpeed[]` | number |  |
| `data[].brakingWarningThreshold` | number |  |
| `data[].comment` | string |  |
| `data[].corneringWarningThreshold` | number |  |
| `data[].deviceFlags.activeFeatures[]` | string |  |
| `data[].deviceFlags.isActiveTrackingAllowed` | boolean |  |
| `data[].deviceFlags.isContinuousConnectAllowed` | boolean |  |
| `data[].deviceFlags.isEngineAllowed` | boolean |  |
| `data[].deviceFlags.isGarminAllowed` | boolean |  |
| `data[].deviceFlags.isHOSAllowed` | boolean |  |
| `data[].deviceFlags.isIridiumAllowed` | boolean |  |
| `data[].deviceFlags.isOdometerAllowed` | boolean |  |
| `data[].deviceFlags.isTripDetailAllowed` | boolean |  |
| `data[].deviceFlags.isUIAllowed` | boolean |  |
| `data[].deviceFlags.isVINAllowed` | boolean |  |
| `data[].devicePlanBillingInfo[].billingLevel` | number |  |
| `data[].devicePlanBillingInfo[].devicePlanName` | string |  |
| `data[].devicePlans[]` | string |  |
| `data[].deviceType` | string |  |
| `data[].disableBuzzer` | boolean |  |
| `data[].enableAuxWarning[]` | boolean |  |
| `data[].enableBeepOnDangerousDriving` | boolean |  |
| `data[].enableBeepOnIdle` | boolean |  |
| `data[].enableBeepOnRpm` | boolean |  |
| `data[].enableControlExternalRelay` | boolean |  |
| `data[].enableMustReprogram` | boolean |  |
| `data[].enableSpeedWarning` | boolean |  |
| `data[].engineHourOffset` | number |  |
| `data[].engineType` | string |  |
| `data[].engineVehicleIdentificationNumber` | string |  |
| `data[].ensureHotStart` | boolean |  |
| `data[].externalDeviceShutDownDelay` | number |  |
| `data[].forceActiveTracking` | boolean |  |
| `data[].fuelTankCapacity` | number |  |
| `data[].goTalkLanguage` | string |  |
| `data[].gpsOffDelay` | number |  |
| `data[].groups[].id` | string |  |
| `data[].id` | string |  |
| `data[].idleMinutes` | number |  |
| `data[].ignoreDownloadsUntil` | string |  |
| `data[].immobilizeArming` | number |  |
| `data[].immobilizeUnit` | boolean |  |
| `data[].isActiveTrackingEnabled` | boolean |  |
| `data[].isAuxIgnTrigger[]` | boolean |  |
| `data[].isAuxInverted[]` | boolean |  |
| `data[].isContinuousConnectEnabled` | boolean |  |
| `data[].isDriverSeatbeltWarningOn` | boolean |  |
| `data[].isIoxConnectionEnabled` | boolean |  |
| `data[].isPassengerSeatbeltWarningOn` | boolean |  |
| `data[].isReverseDetectOn` | boolean |  |
| `data[].isSpeedIndicator` | boolean |  |
| `data[].licensePlate` | string |  |
| `data[].licenseState` | string |  |
| `data[].listenOnlyModeReason` | string |  |
| `data[].major` | number |  |
| `data[].maxSecondsBetweenLogs` | number |  |
| `data[].minAccidentSpeed` | number |  |
| `data[].minor` | number |  |
| `data[].name` | string |  |
| `data[].obdAlertEnabled` | boolean |  |
| `data[].odometerFactor` | number |  |
| `data[].odometerOffset` | number |  |
| `data[].parameterVersion` | number |  |
| `data[].parameterVersionOnDevice` | number |  |
| `data[].pinDevice` | boolean |  |
| `data[].productId` | number |  |
| `data[].rpmValue` | number |  |
| `data[].seatbeltWarningSpeed` | number |  |
| `data[].serialNumber` | string |  |
| `data[].speedingOff` | number |  |
| `data[].speedingOn` | number |  |
| `data[].supportsEngineHours` | boolean |  |
| `data[].timeToDownload` | string |  |
| `data[].timeZoneId` | string |  |
| `data[].vehicleIdentificationNumber` | string |  |
| `data[].vinInfoVehicleType` | number |  |
| `data[].workTime` | string |  |
| `toVersion` | string |  |

## Native endpoint

Through the native Geotab API, this operation is `POST` (base URL `https://{{credentials.server}}/apiv1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-asset-feed.md) for the provider-specific parameters and requirements.

