# Xcelerator: Get Order



```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderTrackingId": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderTrackingId": 1
    },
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
| `orderTrackingId` | number<number> | yes |  |
| `includeDeletedOrders` | boolean | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "afterHoursCharge": 1,
      "altOrderId": 1,
      "altRefId": 1,
      "autoNotifications": [
        {
          "callerId": 1,
          "category": "string",
          "email": "ava@example.com",
          "onDeliveryEtaChange": true,
          "onDeliveryProximityReached": true,
          "onDriverAssigned": true,
          "onNextStopDelivery": true,
          "onNextStopPickup": true,
          "onPickup": true,
          "onPickupEtaChange": true,
          "onPickupProximityReached": true,
          "onPOD": true,
          "onSubmittal": true,
          "phone": "string"
        }
      ],
      "boolean01": true,
      "boolean02": true,
      "boolean03": true,
      "boolean04": true,
      "boolean05": true,
      "caller": "Ava Chen",
      "clientDiscountAmt": 1,
      "clientDiscountDrvAmt": 1,
      "clientRefNo": "string",
      "clientRefNo2": "string",
      "clientRefNo3": "string",
      "clientRefNo4": "string",
      "cod": 1,
      "cODCharge": 1,
      "cODloc": "string",
      "creationUTC": "2026-05-07T12:00:00.000Z",
      "dAddressId": 1,
      "dateTime01": "2026-05-07T12:00:00.000Z",
      "dateTime02": "2026-05-07T12:00:00.000Z",
      "dateTime03": "2026-05-07T12:00:00.000Z",
      "dateTime04": "2026-05-07T12:00:00.000Z",
      "dateTime05": "2026-05-07T12:00:00.000Z",
      "dCity": "Ava Chen",
      "dCoName": "Ava Chen",
      "dContact": "string",
      "decimal01": 1,
      "decimal02": 1,
      "decimal03": 1,
      "decimal04": 1,
      "decimal05": 1,
      "declaredValueCharge": 1,
      "deliveryArrival": "2026-05-07T12:00:00.000Z",
      "deliveryDeparture": "2026-05-07T12:00:00.000Z",
      "deliveryETA": "2026-05-07T12:00:00.000Z",
      "deliveryTargetFrom": "2026-05-07T12:00:00.000Z",
      "deliveryTargetTo": "2026-05-07T12:00:00.000Z",
      "dEmail": "ava@example.com",
      "department": "string",
      "dLatitude": 1,
      "dLocRefNo": 1,
      "dLongitude": 1,
      "dPhone": "string",
      "driverFirstName": "Ava",
      "driverId": 1,
      "driverLastName": "Chen",
      "driverNo": 1,
      "drvCollectAmt": "string",
      "drvCollectLoc": "string",
      "dsms": "string",
      "dSortCode": "string",
      "dSpecInstr": "string",
      "dState": "string",
      "dStreet": "string",
      "dStreet2": "string",
      "dTerminalId": 1,
      "dTimeZoneId": 1,
      "dTimeZoneText": "string",
      "dZip": "string",
      "email": "ava@example.com",
      "grandTotal": 1,
      "hasDLI": true,
      "hasPLI": true,
      "hasPODRTsignature": true,
      "hasPODsignature": true,
      "hasPOPsignature": true,
      "hasVPOD": true,
      "hasVPODRT": true,
      "hasVPOP": true,
      "hourlyCharge": 1,
      "int01": 1,
      "int02": 1,
      "int03": 1,
      "int04": 1,
      "int05": 1,
      "mileageTotal": 1,
      "miscCharge": 1,
      "miscChargeDtl": "string",
      "oDate": "2026-05-07T12:00:00.000Z",
      "onlineDiscountAmt": 1,
      "onlineDiscountDrvAmt": 1,
      "orderCharge": 1,
      "orderDocuments": {},
      "orderEventGPS": {},
      "orderExtras": {},
      "orderMemos": {},
      "orderTrackingId": 1,
      "orderType": "string",
      "otherChg1": 1,
      "otherChg2": 1,
      "packageCharge": 1,
      "pAddressId": 1,
      "pCity": "Ava Chen",
      "pCoName": "Ava Chen",
      "pContact": "string",
      "pEmail": "ava@example.com",
      "phone": "string",
      "pickupArrival": "2026-05-07T12:00:00.000Z",
      "pickupDeparture": "2026-05-07T12:00:00.000Z",
      "pickupETA": "2026-05-07T12:00:00.000Z",
      "pickupTargetFrom": "2026-05-07T12:00:00.000Z",
      "pickupTargetTo": "2026-05-07T12:00:00.000Z",
      "pLatitude": 1,
      "pLocRefNo": 1,
      "pLongitude": 1,
      "pODcompletion": "2026-05-07T12:00:00.000Z",
      "pODname": "Ava Chen",
      "pODnameRT": "Ava Chen",
      "pODRTcompletion": "2026-05-07T12:00:00.000Z",
      "pOPname": "Ava Chen",
      "pPhone": "string",
      "psms": "string",
      "pSortCode": "string",
      "pSpecInstr": "string",
      "pState": "string",
      "pStreet": "string",
      "pStreet2": "string",
      "pTerminalId": 1,
      "pTimeZoneId": 1,
      "pTimeZoneText": "string",
      "pZip": "string",
      "reschedule": true,
      "roundTrip": true,
      "roundTripCharge": 1,
      "routeNo": 1,
      "scheduledUTC": "2026-05-07T12:00:00.000Z",
      "schedulingAuthorizationEnd": "2026-05-07T12:00:00.000Z",
      "schedulingAuthorizationStart": "2026-05-07T12:00:00.000Z",
      "schedulingEarliestService": "2026-05-07T12:00:00.000Z",
      "schedulingFinalConfirmation": "2026-05-07T12:00:00.000Z",
      "schedulingItemsExpected": 1,
      "schedulingItemsMadeAvailable": 1,
      "schedulingLatestService": "2026-05-07T12:00:00.000Z",
      "schedulingStatus": "string",
      "schedulingSubStatusId": 1,
      "schedulingTimeZoneId": 1,
      "sequenceNo": 1,
      "sequenceNo2": 1,
      "serviceId": 1,
      "serviceName": "Ava Chen",
      "specialAttributes": {},
      "specInstr": "string",
      "status": "string",
      "stopOffCharge": 1,
      "stopOffExtras": 1,
      "subtotal": 1,
      "sValue": 1,
      "sWeight": 1,
      "tax1Amount": 1,
      "tax2Amount": 1,
      "text01": "string",
      "text02": "string",
      "text03": "string",
      "text04": "string",
      "text05": "string",
      "thirdPartyCarrierId": 1,
      "thirdPartyTrackingRefNo": "string",
      "tollCharge": 1,
      "totalCharge": 1,
      "totalExtras": 1,
      "totalSurcharges": 1,
      "trackingKey": "string",
      "vehicleId": 1,
      "vehicleName": "Ava Chen",
      "waitTimeCharge": 1,
      "warehousingCharge": 1,
      "weightCharge": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountNo` | string |  |
| `afterHoursCharge` | number |  |
| `altOrderId` | number |  |
| `altRefId` | number |  |
| `autoNotifications[].callerId` | number |  |
| `autoNotifications[].category` | string |  |
| `autoNotifications[].email` | string |  |
| `autoNotifications[].onDeliveryEtaChange` | boolean |  |
| `autoNotifications[].onDeliveryProximityReached` | boolean |  |
| `autoNotifications[].onDriverAssigned` | boolean |  |
| `autoNotifications[].onNextStopDelivery` | boolean |  |
| `autoNotifications[].onNextStopPickup` | boolean |  |
| `autoNotifications[].onPickup` | boolean |  |
| `autoNotifications[].onPickupEtaChange` | boolean |  |
| `autoNotifications[].onPickupProximityReached` | boolean |  |
| `autoNotifications[].onPOD` | boolean |  |
| `autoNotifications[].onSubmittal` | boolean |  |
| `autoNotifications[].phone` | string |  |
| `boolean01` | boolean |  |
| `boolean02` | boolean |  |
| `boolean03` | boolean |  |
| `boolean04` | boolean |  |
| `boolean05` | boolean |  |
| `caller` | string |  |
| `clientDiscountAmt` | number |  |
| `clientDiscountDrvAmt` | number |  |
| `clientRefNo` | string |  |
| `clientRefNo2` | string |  |
| `clientRefNo3` | string |  |
| `clientRefNo4` | string |  |
| `cod` | number |  |
| `cODCharge` | number |  |
| `cODloc` | string |  |
| `creationUTC` | date |  |
| `dAddressId` | number |  |
| `dateTime01` | date |  |
| `dateTime02` | date |  |
| `dateTime03` | date |  |
| `dateTime04` | date |  |
| `dateTime05` | date |  |
| `dCity` | string |  |
| `dCoName` | string |  |
| `dContact` | string |  |
| `decimal01` | number |  |
| `decimal02` | number |  |
| `decimal03` | number |  |
| `decimal04` | number |  |
| `decimal05` | number |  |
| `declaredValueCharge` | number |  |
| `deliveryArrival` | date |  |
| `deliveryDeparture` | date |  |
| `deliveryETA` | date |  |
| `deliveryTargetFrom` | date |  |
| `deliveryTargetTo` | date |  |
| `dEmail` | string |  |
| `department` | string |  |
| `dLatitude` | number |  |
| `dLocRefNo` | number |  |
| `dLongitude` | number |  |
| `dPhone` | string |  |
| `driverFirstName` | string |  |
| `driverId` | number |  |
| `driverLastName` | string |  |
| `driverNo` | number |  |
| `drvCollectAmt` | string |  |
| `drvCollectLoc` | string |  |
| `dsms` | string |  |
| `dSortCode` | string |  |
| `dSpecInstr` | string |  |
| `dState` | string |  |
| `dStreet` | string |  |
| `dStreet2` | string |  |
| `dTerminalId` | number |  |
| `dTimeZoneId` | number |  |
| `dTimeZoneText` | string |  |
| `dZip` | string |  |
| `email` | string |  |
| `grandTotal` | number |  |
| `hasDLI` | boolean |  |
| `hasPLI` | boolean |  |
| `hasPODRTsignature` | boolean |  |
| `hasPODsignature` | boolean |  |
| `hasPOPsignature` | boolean |  |
| `hasVPOD` | boolean |  |
| `hasVPODRT` | boolean |  |
| `hasVPOP` | boolean |  |
| `hourlyCharge` | number |  |
| `int01` | number |  |
| `int02` | number |  |
| `int03` | number |  |
| `int04` | number |  |
| `int05` | number |  |
| `mileageTotal` | number |  |
| `miscCharge` | number |  |
| `miscChargeDtl` | string |  |
| `oDate` | date |  |
| `onlineDiscountAmt` | number |  |
| `onlineDiscountDrvAmt` | number |  |
| `orderCharge` | number |  |
| `orderDocuments` | object |  |
| `orderEventGPS` | object |  |
| `orderExtras` | object |  |
| `orderMemos` | object |  |
| `orderTrackingId` | number |  |
| `orderType` | string |  |
| `otherChg1` | number |  |
| `otherChg2` | number |  |
| `packageCharge` | number |  |
| `pAddressId` | number |  |
| `pCity` | string |  |
| `pCoName` | string |  |
| `pContact` | string |  |
| `pEmail` | string |  |
| `phone` | string |  |
| `pickupArrival` | date |  |
| `pickupDeparture` | date |  |
| `pickupETA` | date |  |
| `pickupTargetFrom` | date |  |
| `pickupTargetTo` | date |  |
| `pLatitude` | number |  |
| `pLocRefNo` | number |  |
| `pLongitude` | number |  |
| `pODcompletion` | date |  |
| `pODname` | string |  |
| `pODnameRT` | string |  |
| `pODRTcompletion` | date |  |
| `pOPname` | string |  |
| `pPhone` | string |  |
| `psms` | string |  |
| `pSortCode` | string |  |
| `pSpecInstr` | string |  |
| `pState` | string |  |
| `pStreet` | string |  |
| `pStreet2` | string |  |
| `pTerminalId` | number |  |
| `pTimeZoneId` | number |  |
| `pTimeZoneText` | string |  |
| `pZip` | string |  |
| `reschedule` | boolean |  |
| `roundTrip` | boolean |  |
| `roundTripCharge` | number |  |
| `routeNo` | number |  |
| `scheduledUTC` | date |  |
| `schedulingAuthorizationEnd` | date |  |
| `schedulingAuthorizationStart` | date |  |
| `schedulingEarliestService` | date |  |
| `schedulingFinalConfirmation` | date |  |
| `schedulingItemsExpected` | number |  |
| `schedulingItemsMadeAvailable` | number |  |
| `schedulingLatestService` | date |  |
| `schedulingStatus` | string |  |
| `schedulingSubStatusId` | number |  |
| `schedulingTimeZoneId` | number |  |
| `sequenceNo` | number |  |
| `sequenceNo2` | number |  |
| `serviceId` | number |  |
| `serviceName` | string |  |
| `specialAttributes` | object |  |
| `specInstr` | string |  |
| `status` | string |  |
| `stopOffCharge` | number |  |
| `stopOffExtras` | number |  |
| `subtotal` | number |  |
| `sValue` | number |  |
| `sWeight` | number |  |
| `tax1Amount` | number |  |
| `tax2Amount` | number |  |
| `text01` | string |  |
| `text02` | string |  |
| `text03` | string |  |
| `text04` | string |  |
| `text05` | string |  |
| `thirdPartyCarrierId` | number |  |
| `thirdPartyTrackingRefNo` | string |  |
| `tollCharge` | number |  |
| `totalCharge` | number |  |
| `totalExtras` | number |  |
| `totalSurcharges` | number |  |
| `trackingKey` | string |  |
| `vehicleId` | number |  |
| `vehicleName` | string |  |
| `waitTimeCharge` | number |  |
| `warehousingCharge` | number |  |
| `weightCharge` | number |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v4/Order/GetOrders` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-order.md) for the provider-specific parameters and requirements.

