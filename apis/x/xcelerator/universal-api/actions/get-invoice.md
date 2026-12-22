# Xcelerator: Get Invoice



```
POST https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-invoice/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Xcelerator `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-invoice/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xcelerator/actions/get-invoice/run', {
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
| `invoiceId` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amount": 1,
      "batchId": 1,
      "clientId": 1,
      "invoiceDetails": [
        {
          "afterHoursCharge": 1,
          "clientDiscountAmt": 1,
          "clientDiscountDrvAmt": 1,
          "clientRefNo": "string",
          "clientRefNo2": "string",
          "clientRefNo3": "string",
          "clientRefNo4": "string",
          "cODAmount": 1,
          "cODCharge": 1,
          "comments": {},
          "declaredValue": 1,
          "deliveryAddress": {
            "addOrUpdate": true,
            "addressID": 1,
            "addrType": "string",
            "city": "string",
            "contact": "string",
            "email": {},
            "fax": {},
            "latitude": 1,
            "locRefNo": {},
            "longitude": 1,
            "mapCode": {},
            "name": "Ava Chen",
            "phone": "string",
            "refNo": "string",
            "sMSnumber": {},
            "specialInstr": "string",
            "state": "string",
            "street": "string",
            "street2": "string",
            "timeZoneID": 1,
            "timeZoneText": "string",
            "zip": "string"
          },
          "deliveryArrival": "2026-05-07T12:00:00.000Z",
          "deliveryDeparture": "2026-05-07T12:00:00.000Z",
          "deliveryTargetFrom": "2026-05-07T12:00:00.000Z",
          "deliveryTargetTo": "2026-05-07T12:00:00.000Z",
          "drvRoundTrip": 1,
          "drvSubAmtFromSTD": 1,
          "dWaitTime": 1,
          "grandTotal": 1,
          "hourlyCharge": 1,
          "insuranceCharge": 1,
          "mileageTotal": 1,
          "miscCharge": 1,
          "miscChargeDtl": "string",
          "onlineDiscountAmt": 1,
          "onlineDiscountDrvAmt": 1,
          "orderCharge": 1,
          "orderTrackingId": "string",
          "otherChg1": 1,
          "otherChg2": 1,
          "packageCharge": 1,
          "pickupAddress": {
            "addOrUpdate": true,
            "addressID": 1,
            "addrType": "string",
            "city": "string",
            "contact": "string",
            "email": {},
            "fax": {},
            "latitude": 1,
            "locRefNo": {},
            "longitude": 1,
            "mapCode": {},
            "name": "Ava Chen",
            "phone": "string",
            "refNo": "string",
            "sMSnumber": {},
            "specialInstr": "string",
            "state": "string",
            "street": "string",
            "street2": "string",
            "timeZoneID": 1,
            "timeZoneText": "string",
            "zip": "string"
          },
          "pickupArrival": "2026-05-07T12:00:00.000Z",
          "pickupDeparture": "2026-05-07T12:00:00.000Z",
          "pickupTargetFrom": "2026-05-07T12:00:00.000Z",
          "pickupTargetTo": "2026-05-07T12:00:00.000Z",
          "pODcompletion": "2026-05-07T12:00:00.000Z",
          "pODname": "Ava Chen",
          "pODnameRT": "Ava Chen",
          "pODsignature": "string",
          "pODsignatureRT": {},
          "pOPname": "Ava Chen",
          "pOPsignature": {},
          "pWaitTime": 1,
          "roundTrip": true,
          "roundTripCharge": 1,
          "service": "string",
          "shipmentWeight": 1,
          "stopOffCharge": 1,
          "stopOffExtras": 1,
          "subtotal": 1,
          "tax1Amount": 1,
          "tax2Amount": 1,
          "tollCharge": 1,
          "totalCharge": 1,
          "totalExtras": 1,
          "totalSurcharges": 1,
          "vehicle": "string",
          "waitTimeCharge": 1,
          "warehousingCharge": 1,
          "weightCharge": 1
        }
      ],
      "invoiceId": 1,
      "invoiceNo": "string",
      "paidAmount": 1,
      "status": "string",
      "timeStamp": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amount` | number |  |
| `batchId` | number |  |
| `clientId` | number |  |
| `invoiceDetails[].afterHoursCharge` | number |  |
| `invoiceDetails[].clientDiscountAmt` | number |  |
| `invoiceDetails[].clientDiscountDrvAmt` | number |  |
| `invoiceDetails[].clientRefNo` | string |  |
| `invoiceDetails[].clientRefNo2` | string |  |
| `invoiceDetails[].clientRefNo3` | string |  |
| `invoiceDetails[].clientRefNo4` | string |  |
| `invoiceDetails[].cODAmount` | number |  |
| `invoiceDetails[].cODCharge` | number |  |
| `invoiceDetails[].comments` | object |  |
| `invoiceDetails[].declaredValue` | number |  |
| `invoiceDetails[].deliveryAddress.addOrUpdate` | boolean |  |
| `invoiceDetails[].deliveryAddress.addressID` | number |  |
| `invoiceDetails[].deliveryAddress.addrType` | string |  |
| `invoiceDetails[].deliveryAddress.city` | string |  |
| `invoiceDetails[].deliveryAddress.contact` | string |  |
| `invoiceDetails[].deliveryAddress.email` | object |  |
| `invoiceDetails[].deliveryAddress.fax` | object |  |
| `invoiceDetails[].deliveryAddress.latitude` | number |  |
| `invoiceDetails[].deliveryAddress.locRefNo` | object |  |
| `invoiceDetails[].deliveryAddress.longitude` | number |  |
| `invoiceDetails[].deliveryAddress.mapCode` | object |  |
| `invoiceDetails[].deliveryAddress.name` | string |  |
| `invoiceDetails[].deliveryAddress.phone` | string |  |
| `invoiceDetails[].deliveryAddress.refNo` | string |  |
| `invoiceDetails[].deliveryAddress.sMSnumber` | object |  |
| `invoiceDetails[].deliveryAddress.specialInstr` | string |  |
| `invoiceDetails[].deliveryAddress.state` | string |  |
| `invoiceDetails[].deliveryAddress.street` | string |  |
| `invoiceDetails[].deliveryAddress.street2` | string |  |
| `invoiceDetails[].deliveryAddress.timeZoneID` | number |  |
| `invoiceDetails[].deliveryAddress.timeZoneText` | string |  |
| `invoiceDetails[].deliveryAddress.zip` | string |  |
| `invoiceDetails[].deliveryArrival` | date |  |
| `invoiceDetails[].deliveryDeparture` | date |  |
| `invoiceDetails[].deliveryTargetFrom` | date |  |
| `invoiceDetails[].deliveryTargetTo` | date |  |
| `invoiceDetails[].drvRoundTrip` | number |  |
| `invoiceDetails[].drvSubAmtFromSTD` | number |  |
| `invoiceDetails[].dWaitTime` | number |  |
| `invoiceDetails[].grandTotal` | number |  |
| `invoiceDetails[].hourlyCharge` | number |  |
| `invoiceDetails[].insuranceCharge` | number |  |
| `invoiceDetails[].mileageTotal` | number |  |
| `invoiceDetails[].miscCharge` | number |  |
| `invoiceDetails[].miscChargeDtl` | string |  |
| `invoiceDetails[].onlineDiscountAmt` | number |  |
| `invoiceDetails[].onlineDiscountDrvAmt` | number |  |
| `invoiceDetails[].orderCharge` | number |  |
| `invoiceDetails[].orderTrackingId` | string |  |
| `invoiceDetails[].otherChg1` | number |  |
| `invoiceDetails[].otherChg2` | number |  |
| `invoiceDetails[].packageCharge` | number |  |
| `invoiceDetails[].pickupAddress.addOrUpdate` | boolean |  |
| `invoiceDetails[].pickupAddress.addressID` | number |  |
| `invoiceDetails[].pickupAddress.addrType` | string |  |
| `invoiceDetails[].pickupAddress.city` | string |  |
| `invoiceDetails[].pickupAddress.contact` | string |  |
| `invoiceDetails[].pickupAddress.email` | object |  |
| `invoiceDetails[].pickupAddress.fax` | object |  |
| `invoiceDetails[].pickupAddress.latitude` | number |  |
| `invoiceDetails[].pickupAddress.locRefNo` | object |  |
| `invoiceDetails[].pickupAddress.longitude` | number |  |
| `invoiceDetails[].pickupAddress.mapCode` | object |  |
| `invoiceDetails[].pickupAddress.name` | string |  |
| `invoiceDetails[].pickupAddress.phone` | string |  |
| `invoiceDetails[].pickupAddress.refNo` | string |  |
| `invoiceDetails[].pickupAddress.sMSnumber` | object |  |
| `invoiceDetails[].pickupAddress.specialInstr` | string |  |
| `invoiceDetails[].pickupAddress.state` | string |  |
| `invoiceDetails[].pickupAddress.street` | string |  |
| `invoiceDetails[].pickupAddress.street2` | string |  |
| `invoiceDetails[].pickupAddress.timeZoneID` | number |  |
| `invoiceDetails[].pickupAddress.timeZoneText` | string |  |
| `invoiceDetails[].pickupAddress.zip` | string |  |
| `invoiceDetails[].pickupArrival` | date |  |
| `invoiceDetails[].pickupDeparture` | date |  |
| `invoiceDetails[].pickupTargetFrom` | date |  |
| `invoiceDetails[].pickupTargetTo` | date |  |
| `invoiceDetails[].pODcompletion` | date |  |
| `invoiceDetails[].pODname` | string |  |
| `invoiceDetails[].pODnameRT` | string |  |
| `invoiceDetails[].pODsignature` | string |  |
| `invoiceDetails[].pODsignatureRT` | object |  |
| `invoiceDetails[].pOPname` | string |  |
| `invoiceDetails[].pOPsignature` | object |  |
| `invoiceDetails[].pWaitTime` | number |  |
| `invoiceDetails[].roundTrip` | boolean |  |
| `invoiceDetails[].roundTripCharge` | number |  |
| `invoiceDetails[].service` | string |  |
| `invoiceDetails[].shipmentWeight` | number |  |
| `invoiceDetails[].stopOffCharge` | number |  |
| `invoiceDetails[].stopOffExtras` | number |  |
| `invoiceDetails[].subtotal` | number |  |
| `invoiceDetails[].tax1Amount` | number |  |
| `invoiceDetails[].tax2Amount` | number |  |
| `invoiceDetails[].tollCharge` | number |  |
| `invoiceDetails[].totalCharge` | number |  |
| `invoiceDetails[].totalExtras` | number |  |
| `invoiceDetails[].totalSurcharges` | number |  |
| `invoiceDetails[].vehicle` | string |  |
| `invoiceDetails[].waitTimeCharge` | number |  |
| `invoiceDetails[].warehousingCharge` | number |  |
| `invoiceDetails[].weightCharge` | number |  |
| `invoiceId` | number |  |
| `invoiceNo` | string |  |
| `paidAmount` | number |  |
| `status` | string |  |
| `timeStamp` | date |  |

## Native endpoint

Through the native Xcelerator API, this operation is `GET v1/Invoice/GetInvoice` (base URL `{{credentials.baseURL}}/Axis/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-invoice.md) for the provider-specific parameters and requirements.

