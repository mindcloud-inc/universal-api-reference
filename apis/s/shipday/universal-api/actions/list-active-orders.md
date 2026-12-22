# Shipday: List Active Orders

Retrieves active orders from Shipday.

```
POST https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-active-orders/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Shipday `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-active-orders/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/shipday/actions/list-active-orders/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "activityLog": {
        "expectedDeliveryDate": "2026-05-07T12:00:00.000Z",
        "expectedDeliveryTime": "2026-05-07T12:00:00.000Z",
        "expectedPickupTime": "2026-05-07T12:00:00.000Z",
        "placementTime": "2026-05-07T12:00:00.000Z"
      },
      "costing": {
        "cashTip": 1,
        "deliveryFee": 1,
        "discountAmount": 1,
        "tax": 1,
        "tip": 1,
        "totalCost": 1
      },
      "customer": {
        "address": "string",
        "emailAddress": "ava@example.com",
        "id": 1,
        "latitude": 1,
        "longitude": 1,
        "name": "Ava Chen",
        "phoneNumber": "string"
      },
      "deliveryInstruction": "string",
      "distance": 1,
      "etaTime": "string",
      "idRequired": true,
      "orderId": 1,
      "orderItems": [
        {
          "detail": "string",
          "name": "Ava Chen",
          "quantity": 1,
          "unitPrice": 1
        }
      ],
      "orderNumber": "string",
      "orderSeqNum": 1,
      "orderStatus": {
        "accepted": true,
        "incomplete": true,
        "orderState": "string"
      },
      "orderStatusAdmin": "string",
      "parentId": 1,
      "pickupInstruction": "string",
      "restaurant": {
        "address": "string",
        "id": 1,
        "latitude": 1,
        "longitude": 1,
        "name": "Ava Chen",
        "phoneNumber": "string"
      },
      "schedule": true,
      "thirdPartyAssignedAnytime": true,
      "trackingLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activityLog.expectedDeliveryDate` | date |  |
| `activityLog.expectedDeliveryTime` | date |  |
| `activityLog.expectedPickupTime` | date |  |
| `activityLog.placementTime` | date |  |
| `costing.cashTip` | number |  |
| `costing.deliveryFee` | number |  |
| `costing.discountAmount` | number |  |
| `costing.tax` | number |  |
| `costing.tip` | number |  |
| `costing.totalCost` | number |  |
| `customer.address` | string |  |
| `customer.emailAddress` | string |  |
| `customer.id` | number |  |
| `customer.latitude` | number |  |
| `customer.longitude` | number |  |
| `customer.name` | string |  |
| `customer.phoneNumber` | string |  |
| `deliveryInstruction` | string |  |
| `distance` | number |  |
| `etaTime` | string |  |
| `idRequired` | boolean |  |
| `orderId` | number |  |
| `orderItems[].detail` | string |  |
| `orderItems[].name` | string |  |
| `orderItems[].quantity` | number |  |
| `orderItems[].unitPrice` | number |  |
| `orderNumber` | string |  |
| `orderSeqNum` | number |  |
| `orderStatus.accepted` | boolean |  |
| `orderStatus.incomplete` | boolean |  |
| `orderStatus.orderState` | string |  |
| `orderStatusAdmin` | string |  |
| `parentId` | number |  |
| `pickupInstruction` | string |  |
| `restaurant.address` | string |  |
| `restaurant.id` | number |  |
| `restaurant.latitude` | number |  |
| `restaurant.longitude` | number |  |
| `restaurant.name` | string |  |
| `restaurant.phoneNumber` | string |  |
| `schedule` | boolean |  |
| `thirdPartyAssignedAnytime` | boolean |  |
| `trackingLink` | string |  |

## Native endpoint

Through the native Shipday API, this operation is `GET /orders` (base URL `https://api.shipday.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-active-orders.md) for the provider-specific parameters and requirements.

