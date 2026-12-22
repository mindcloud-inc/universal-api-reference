# Ship24: Get Tracking Results by Tracking Number

Retrieves tracking results by tracking number from Ship24.

```
POST https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracking-results-by-tracking-number/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Ship24 `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracking-results-by-tracking-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "trackingNumber": "9400115901047177598206"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ship24/actions/get-tracking-results-by-tracking-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "trackingNumber": "9400115901047177598206"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `trackingNumber` | string | yes | Tracking number of the shipment. Example: `9400115901047177598206`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "shipment": {
        "delivery": {
          "courierEstimatedDeliveryDate": {},
          "estimatedDeliveryDate": {},
          "service": {},
          "signedBy": {}
        },
        "destinationCountryCode": {},
        "originCountryCode": {},
        "recipient": {
          "address": {},
          "city": {},
          "name": {},
          "postCode": {},
          "subdivision": {}
        },
        "shipmentId": {},
        "statusCategory": {},
        "statusCode": {},
        "statusMilestone": {},
        "trackingNumbers": [
          {
            "tn": "string"
          }
        ]
      },
      "statistics": {
        "timestamps": {
          "availableForPickupDatetime": {},
          "deliveredDatetime": {},
          "exceptionDatetime": {},
          "failedAttemptDatetime": {},
          "infoReceivedDatetime": {},
          "inTransitDatetime": {},
          "outForDeliveryDatetime": {}
        }
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `shipment.delivery.courierEstimatedDeliveryDate` | object |  |
| `shipment.delivery.estimatedDeliveryDate` | object |  |
| `shipment.delivery.service` | object |  |
| `shipment.delivery.signedBy` | object |  |
| `shipment.destinationCountryCode` | object |  |
| `shipment.originCountryCode` | object |  |
| `shipment.recipient.address` | object |  |
| `shipment.recipient.city` | object |  |
| `shipment.recipient.name` | object |  |
| `shipment.recipient.postCode` | object |  |
| `shipment.recipient.subdivision` | object |  |
| `shipment.shipmentId` | object |  |
| `shipment.statusCategory` | object |  |
| `shipment.statusCode` | object |  |
| `shipment.statusMilestone` | object |  |
| `shipment.trackingNumbers[].tn` | string |  |
| `statistics.timestamps.availableForPickupDatetime` | object |  |
| `statistics.timestamps.deliveredDatetime` | object |  |
| `statistics.timestamps.exceptionDatetime` | object |  |
| `statistics.timestamps.failedAttemptDatetime` | object |  |
| `statistics.timestamps.infoReceivedDatetime` | object |  |
| `statistics.timestamps.inTransitDatetime` | object |  |
| `statistics.timestamps.outForDeliveryDatetime` | object |  |

## Native endpoint

Through the native Ship24 API, this operation is `POST /public/v1/tracking/search` (base URL `https://api.ship24.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-tracking-results-by-tracking-number.md) for the provider-specific parameters and requirements.

