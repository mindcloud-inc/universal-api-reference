# Xcelerator Universal API Examples

These examples use the MindCloud API key and Xcelerator connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get All Orders

Get all orders for a given date range (max 7 days)

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-all-orders/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-all-orders/run', {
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

Example response:

```json
{
  "success": true,
  "data": [
    {
      "accountNo": "string",
      "afterHoursCharge": 1,
      "altOrderId": 1,
      "altRefId": 1,
      "boolean01": true,
      "boolean02": true,
      "boolean03": true,
      "boolean04": true,
      "boolean05": true,
      "caller": "string",
      "clientDiscountAmt": 1,
      "clientDiscountDrvAmt": 1,
      "clientRefNo": "string",
      "clientRefNo2": "string",
      "clientRefNo3": "string",
      "clientRefNo4": "string",
      "cod": 1,
      "cODCharge": 1,
      "cODloc": 1,
      "creationUTC": "string",
      "dAddressId": 1,
      "dateTime01": {},
      "dateTime02": {},
      "dateTime03": {},
      "dateTime04": {},
      "dateTime05": {},
      "dCity": "Ava Chen",
      "dCoName": "Ava Chen",
      "dContact": "string",
      "decimal01": 1,
      "decimal02": 1,
      "decimal03": 1,
      "decimal04": 1,
      "decimal05": 1,
      "declaredValueCharge": 1,
      "deliveryArrival": "string",
      "deliveryDeparture": "string",
      "deliveryETA": "string",
      "deliveryTargetFrom": "string",
      "deliveryTargetTo": "string",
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
      "oDate": "string",
      "onlineDiscountAmt": 1,
      "onlineDiscountDrvAmt": 1,
      "orderCharge": 1,
      "orderDocuments": [
        "string"
      ],
      "orderEventGPS": [
        "string"
      ],
      "orderExtras": [
        "string"
      ],
      "orderMemos": [
        "string"
      ],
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
      "pickupArrival": "string",
      "pickupDeparture": "string",
      "pickupETA": "string",
      "pickupTargetFrom": "string",
      "pickupTargetTo": "string",
      "pLatitude": 1,
      "pLocRefNo": 1,
      "pLongitude": 1,
      "pODcompletion": "string",
      "pODname": "Ava Chen",
      "pODnameRT": "Ava Chen",
      "pODRTcompletion": {},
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
      "scheduledUTC": "string",
      "schedulingAuthorizationEnd": {},
      "schedulingAuthorizationStart": {},
      "schedulingEarliestService": {},
      "schedulingFinalConfirmation": "string",
      "schedulingItemsExpected": 1,
      "schedulingItemsMadeAvailable": 1,
      "schedulingLatestService": {},
      "schedulingStatus": "string",
      "schedulingSubStatusId": 1,
      "schedulingTimeZoneId": 1,
      "sequenceNo": 1,
      "sequenceNo2": 1,
      "serviceId": 1,
      "serviceName": "Ava Chen",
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
      "thirdPartyTrackingRefNo": 1,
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

See the full [Get All Orders action reference](actions/get-all-orders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xcelerator/latest/actions/get-all-orders).

## Create Orders



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/create-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orders[].accountNo": "string",
    "orders[].serviceId": 1,
    "orders[].vehicleId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/create-orders/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orders[].accountNo": "string",
      "orders[].serviceId": 1,
      "orders[].vehicleId": 1
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Create Orders action reference](actions/create-orders.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xcelerator/latest/actions/create-orders).
