# Amazon Seller: Get Order Address

Retrieves an order shipping address from Amazon Seller.

```
POST https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-order-address/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Amazon Seller `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-order-address/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/amazonSeller/actions/get-order-address/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | The Amazon order identifier in 3-7-7 format. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "amazonOrderId": "string",
      "buyerCompanyName": "Ava Chen",
      "deliveryPreferences": {
        "addressInstructions": "string",
        "otherAttributes": [
          "string"
        ],
        "preferredDeliveryTime": {
          "businessHours": [
            {
              "dayOfWeek": "string",
              "openIntervals": [
                {
                  "endTime": {
                    "hour": 1,
                    "minute": 1
                  },
                  "startTime": {
                    "hour": 1,
                    "minute": 1
                  }
                }
              ]
            }
          ]
        }
      },
      "shippingAddress": {
        "addressLine1": "string",
        "addressType": "string",
        "city": "string",
        "countryCode": "string",
        "name": "Ava Chen",
        "postalCode": "string",
        "stateOrRegion": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `amazonOrderId` | string |  |
| `buyerCompanyName` | string |  |
| `deliveryPreferences.addressInstructions` | string |  |
| `deliveryPreferences.otherAttributes[]` | string |  |
| `deliveryPreferences.preferredDeliveryTime.businessHours[].dayOfWeek` | string |  |
| `deliveryPreferences.preferredDeliveryTime.businessHours[].openIntervals[].endTime.hour` | number |  |
| `deliveryPreferences.preferredDeliveryTime.businessHours[].openIntervals[].endTime.minute` | number |  |
| `deliveryPreferences.preferredDeliveryTime.businessHours[].openIntervals[].startTime.hour` | number |  |
| `deliveryPreferences.preferredDeliveryTime.businessHours[].openIntervals[].startTime.minute` | number |  |
| `shippingAddress.addressLine1` | string |  |
| `shippingAddress.addressType` | string |  |
| `shippingAddress.city` | string |  |
| `shippingAddress.countryCode` | string |  |
| `shippingAddress.name` | string |  |
| `shippingAddress.postalCode` | string |  |
| `shippingAddress.stateOrRegion` | string |  |

## Native endpoint

Through the native Amazon Seller API, this operation is `GET orders/v0/orders/:orderId/address` (base URL `https://{{credentials.environment}}-{{credentials.region}}.amazon.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-order-address.md) for the provider-specific parameters and requirements.

