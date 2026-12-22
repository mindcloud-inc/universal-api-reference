# iPaymu: Calculate COD Shipping

Calculate shipping costs for an iPaymu cash-on-delivery shipment.

```
POST https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/calculate-cod-shipping/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a iPaymu `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/calculate-cod-shipping/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "destination_area_id": "string",
    "pickup_area_id": "string",
    "weight": 1,
    "amount": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/iPaymu/actions/calculate-cod-shipping/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "destination_area_id": "string",
      "pickup_area_id": "string",
      "weight": 1,
      "amount": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `destination_area_id` | string | yes | Destination area identifier. |
| `pickup_area_id` | string | yes | Pickup area identifier. |
| `weight` | number | yes | Shipment weight in kilograms. |
| `amount` | number | yes | Order amount. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "label": "string",
      "serviceName": "Ava Chen",
      "shippingFee": 1,
      "shippingName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `label` | string |  |
| `serviceName` | string |  |
| `shippingFee` | number |  |
| `shippingName` | string |  |

## Native endpoint

Through the native iPaymu API, this operation is `POST /cod/shipping-calculate` (base URL `https://my.ipaymu.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/calculate-cod-shipping.md) for the provider-specific parameters and requirements.

