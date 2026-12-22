# Xcelerator: Get Completed Orders

Get all completed orders

```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-completed-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-completed-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "fromDate": "2026-05-07T12:00:00.000Z",
    "toDate": "2026-05-07T12:00:00.000Z"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-completed-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "fromDate": "2026-05-07T12:00:00.000Z",
      "toDate": "2026-05-07T12:00:00.000Z"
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
| `fromDate` | date | yes |  |
| `toDate` | date | yes |  |
| `queryDate` | list | no | Default: `POD_Completion`. |
| `includePackages` | boolean | no | Default: `true`. |
| `includeExtras` | boolean | no | Default: `true`. |
| `includeStatusCodes` | boolean | no | Default: `true`. |
| `includeDocuments` | boolean | no | Default: `true`. |
| `includeAttributes` | boolean | no | Example: `false`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "afterHoursCharge": 1,
      "altOrderId": 1,
      "altRefId": {},
      "autoNotifications": {},
      "boolean01": {},
      "boolean02": {},
      "boolean03": {},
      "boolean04": {},
      "boolean05": {},
      "caller": "string",
      "clientDiscountAmt": 1,
      "clientDiscountDrvAmt": {},
      "clientRefNo": "string",
      "clientRefNo2": "string",
      "clientRefNo3": "string",
      "clientRefNo4": "string",
      "cod": 1,
      "cODCharge": 1,
      "cODloc": {},
      "creationUTC": "string",
      "dAddressId": 1,
      "dateTime01": {},
      "dateTime02": {},
      "dateTime03": {},
      "dateTime04": {},
      "dateTime05": {},
      "dCity": "string",
      "dCoName": "Ava Chen",
      "dContact": "string",
      "decimal01": {},
      "decimal02": {},
      "decimal03": {},
      "decimal04": {},
      "decimal05": {},
      "declaredValueCharge": {},
      "deliveryArrival": "string",
      "deliveryDeparture": "string",
      "deliveryETA": {},
      "deliveryTargetFrom": "string",
      "deliveryTargetTo": "string",
      "dEmail": {},
      "department": "string",
      "dLatitude": 1,
      "dLocRefNo": {},
      "dLongitude": 1,
      "dPhone": "string",
      "driverFirstName": "Ava",
      "driverId": 1,
      "driverLastName": "Chen",
      "driverNo": "string",
      "drvCollectAmt": "string",
      "drvCollectLoc": "string",
      "dsms": {},
      "dSortCode": {},
      "dSpecInstr": "string",
      "dState": "string",
      "dStreet": "string",
      "dStreet2": "string",
      "dTerminalId": {},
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
      "int01": {},
      "int02": {},
      "int03": {},
      "int04": {},
      "int05": {},
      "mileageTotal": 1,
      "miscCharge": 1,
      "miscChargeDtl": "string",
      "oDate": "string",
      "onlineDiscountAmt": 1,
      "onlineDiscountDrvAmt": {},
      "orderCharge": 1,
      "orderEventGPS": {},
      "orderExtras": {},
      "orderMemos": {},
      "orderOpenForms": {},
      "orderPackageItems": [
        {
          "height": 1,
          "legPD": true,
          "legRT": true,
          "length": 1,
          "masterPackageRefNo": {},
          "nonDeliverable": true,
          "packageId": 1,
          "packageName": "Ava Chen",
          "refNo": "string",
          "refNo2": "string",
          "refNo3": "string",
          "refNo4": "string",
          "weight": 1,
          "width": 1
        }
      ],
      "orderPackages": [
        {
          "packageCount": 1,
          "packageName": "Ava Chen"
        }
      ],
      "orderTrackingId": 1,
      "orderType": "string",
      "otherChg1": 1,
      "otherChg2": 1,
      "packageCharge": 1,
      "pAddressId": 1,
      "pCity": "string",
      "pCoName": "Ava Chen",
      "pContact": "string",
      "pEmail": {},
      "phone": "string",
      "pickupArrival": "string",
      "pickupDeparture": "string",
      "pickupETA": {},
      "pickupTargetFrom": "string",
      "pickupTargetTo": "string",
      "pLatitude": 1,
      "pLocRefNo": {},
      "pLongitude": 1,
      "pODcompletion": "string",
      "pODname": "Ava Chen",
      "pODnameRT": "Ava Chen",
      "pODRTcompletion": "string",
      "pOPname": "Ava Chen",
      "pPhone": "string",
      "psms": {},
      "pSortCode": {},
      "pSpecInstr": "string",
      "pState": "string",
      "pStreet": "string",
      "pStreet2": "string",
      "pTerminalId": {},
      "pTimeZoneId": 1,
      "pTimeZoneText": "string",
      "pZip": "string",
      "reschedule": true,
      "roundTrip": true,
      "roundTripCharge": 1,
      "routeNo": {},
      "scheduledUTC": "string",
      "schedulingAuthorizationEnd": {},
      "schedulingAuthorizationStart": {},
      "schedulingEarliestService": {},
      "schedulingFinalConfirmation": {},
      "schedulingItemsExpected": {},
      "schedulingItemsMadeAvailable": {},
      "schedulingLatestService": {},
      "schedulingStatus": "string",
      "schedulingSubStatusId": {},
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
      "text01": {},
      "text02": {},
      "text03": {},
      "text04": {},
      "text05": {},
      "thirdPartyCarrierId": {},
      "thirdPartyTrackingRefNo": {},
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
| `altRefId` | object |  |
| `autoNotifications` | object |  |
| `boolean01` | object |  |
| `boolean02` | object |  |
| `boolean03` | object |  |
| `boolean04` | object |  |
| `boolean05` | object |  |
| `caller` | string |  |
| `clientDiscountAmt` | number |  |
| `clientDiscountDrvAmt` | object |  |
| `clientRefNo` | string |  |
| `clientRefNo2` | string |  |
| `clientRefNo3` | string |  |
| `clientRefNo4` | string |  |
| `cod` | number |  |
| `cODCharge` | number |  |
| `cODloc` | object |  |
| `creationUTC` | string |  |
| `dAddressId` | number |  |
| `dateTime01` | object |  |
| `dateTime02` | object |  |
| `dateTime03` | object |  |
| `dateTime04` | object |  |
| `dateTime05` | object |  |
| `dCity` | string |  |
| `dCoName` | string |  |
| `dContact` | string |  |
| `decimal01` | object |  |
| `decimal02` | object |  |
| `decimal03` | object |  |
| `decimal04` | object |  |
| `decimal05` | object |  |
| `declaredValueCharge` | object |  |
| `deliveryArrival` | string |  |
| `deliveryDeparture` | string |  |
| `deliveryETA` | object |  |
| `deliveryTargetFrom` | string |  |
| `deliveryTargetTo` | string |  |
| `dEmail` | object |  |
| `department` | string |  |
| `dLatitude` | number |  |
| `dLocRefNo` | object |  |
| `dLongitude` | number |  |
| `dPhone` | string |  |
| `driverFirstName` | string |  |
| `driverId` | number |  |
| `driverLastName` | string |  |
| `driverNo` | string |  |
| `drvCollectAmt` | string |  |
| `drvCollectLoc` | string |  |
| `dsms` | object |  |
| `dSortCode` | object |  |
| `dSpecInstr` | string |  |
| `dState` | string |  |
| `dStreet` | string |  |
| `dStreet2` | string |  |
| `dTerminalId` | object |  |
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
| `int01` | object |  |
| `int02` | object |  |
| `int03` | object |  |
| `int04` | object |  |
| `int05` | object |  |
| `mileageTotal` | number |  |
| `miscCharge` | number |  |
| `miscChargeDtl` | string |  |
| `oDate` | string |  |
| `onlineDiscountAmt` | number |  |
| `onlineDiscountDrvAmt` | object |  |
| `orderCharge` | number |  |
| `orderEventGPS` | object |  |
| `orderExtras` | object |  |
| `orderMemos` | object |  |
| `orderOpenForms` | object |  |
| `orderPackageItems[].height` | number |  |
| `orderPackageItems[].legPD` | boolean |  |
| `orderPackageItems[].legRT` | boolean |  |
| `orderPackageItems[].length` | number |  |
| `orderPackageItems[].masterPackageRefNo` | object |  |
| `orderPackageItems[].nonDeliverable` | boolean |  |
| `orderPackageItems[].packageId` | number |  |
| `orderPackageItems[].packageName` | string |  |
| `orderPackageItems[].refNo` | string |  |
| `orderPackageItems[].refNo2` | string |  |
| `orderPackageItems[].refNo3` | string |  |
| `orderPackageItems[].refNo4` | string |  |
| `orderPackageItems[].weight` | number |  |
| `orderPackageItems[].width` | number |  |
| `orderPackages[].packageCount` | number |  |
| `orderPackages[].packageName` | string |  |
| `orderTrackingId` | number |  |
| `orderType` | string |  |
| `otherChg1` | number |  |
| `otherChg2` | number |  |
| `packageCharge` | number |  |
| `pAddressId` | number |  |
| `pCity` | string |  |
| `pCoName` | string |  |
| `pContact` | string |  |
| `pEmail` | object |  |
| `phone` | string |  |
| `pickupArrival` | string |  |
| `pickupDeparture` | string |  |
| `pickupETA` | object |  |
| `pickupTargetFrom` | string |  |
| `pickupTargetTo` | string |  |
| `pLatitude` | number |  |
| `pLocRefNo` | object |  |
| `pLongitude` | number |  |
| `pODcompletion` | string |  |
| `pODname` | string |  |
| `pODnameRT` | string |  |
| `pODRTcompletion` | string |  |
| `pOPname` | string |  |
| `pPhone` | string |  |
| `psms` | object |  |
| `pSortCode` | object |  |
| `pSpecInstr` | string |  |
| `pState` | string |  |
| `pStreet` | string |  |
| `pStreet2` | string |  |
| `pTerminalId` | object |  |
| `pTimeZoneId` | number |  |
| `pTimeZoneText` | string |  |
| `pZip` | string |  |
| `reschedule` | boolean |  |
| `roundTrip` | boolean |  |
| `roundTripCharge` | number |  |
| `routeNo` | object |  |
| `scheduledUTC` | string |  |
| `schedulingAuthorizationEnd` | object |  |
| `schedulingAuthorizationStart` | object |  |
| `schedulingEarliestService` | object |  |
| `schedulingFinalConfirmation` | object |  |
| `schedulingItemsExpected` | object |  |
| `schedulingItemsMadeAvailable` | object |  |
| `schedulingLatestService` | object |  |
| `schedulingStatus` | string |  |
| `schedulingSubStatusId` | object |  |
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
| `text01` | object |  |
| `text02` | object |  |
| `text03` | object |  |
| `text04` | object |  |
| `text05` | object |  |
| `thirdPartyCarrierId` | object |  |
| `thirdPartyTrackingRefNo` | object |  |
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

Through the native Xcelerator API, this operation is `GET v4/Order/GetCompletedOrders` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-completed-orders.md) for the provider-specific parameters and requirements.

