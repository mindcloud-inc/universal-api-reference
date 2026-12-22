# OTO: Check Delivery Fee

Checks delivery fees in the OTO API.

```
POST https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-delivery-fee/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a OTO `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-delivery-fee/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "weight": "string",
    "totalDue": 1,
    "originCity": "string",
    "destinationCity": "string",
    "height": 1,
    "width": 1,
    "length": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/oTO/actions/check-delivery-fee/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "weight": "string",
      "totalDue": 1,
      "originCity": "string",
      "destinationCity": "string",
      "height": 1,
      "width": 1,
      "length": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `weight` | string | yes | Shipment weight used for the fee estimate. |
| `totalDue` | number | yes | COD or order total due amount. |
| `originCity` | string | yes | Origin city name. |
| `destinationCity` | string | yes | Destination city name. |
| `height` | number | yes | Package height. |
| `width` | number | yes | Package width. |
| `length` | number | yes | Package length. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveryCompany": [
        {}
      ],
      "success": true,
      "traceId": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveryCompany` | array<object> |  |
| `success` | boolean |  |
| `traceId` | string |  |

## Native endpoint

Through the native OTO API, this operation is `POST /checkDeliveryFee` (base URL `https://api.tryoto.com/rest/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/check-delivery-fee.md) for the provider-specific parameters and requirements.

