# Easyship: Request Rates

Retrieves shipping rates from Easyship.

```
POST https://connect.mindcloud.co/v2/universal/apps/easyship/actions/request-rates/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Easyship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/easyship/actions/request-rates/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "originAddress": {},
    "destinationAddress": {},
    "parcels[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/easyship/actions/request-rates/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "originAddress": {},
      "destinationAddress": {},
      "parcels[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `originAddress` | object | yes | Origin address object for the shipment rate request. |
| `destinationAddress` | object | yes | Destination address object for the shipment rate request. |
| `parcels[]` | array<object> | yes | Parcels array for the shipment rate request. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "availableHandoverOptions": [
        "string"
      ],
      "costRank": 1,
      "courierService": {
        "id": "string",
        "name": "Ava Chen",
        "umbrellaName": "Ava Chen"
      },
      "currency": "string",
      "deliveryTimeRank": 1,
      "description": "string",
      "fullDescription": "string",
      "incoterms": "string",
      "maxDeliveryTime": 1,
      "minDeliveryTime": 1,
      "paymentRecipient": "string",
      "shipmentChargeTotal": 1,
      "totalCharge": 1,
      "valueForMoneyRank": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `availableHandoverOptions` | array<string> |  |
| `costRank` | number |  |
| `courierService.id` | string |  |
| `courierService.name` | string |  |
| `courierService.umbrellaName` | string |  |
| `currency` | string |  |
| `deliveryTimeRank` | number |  |
| `description` | string |  |
| `fullDescription` | string |  |
| `incoterms` | string |  |
| `maxDeliveryTime` | number |  |
| `minDeliveryTime` | number |  |
| `paymentRecipient` | string |  |
| `shipmentChargeTotal` | number |  |
| `totalCharge` | number |  |
| `valueForMoneyRank` | number |  |

## Native endpoint

Through the native Easyship API, this operation is `POST /rates` (base URL `https://public-api.easyship.com/2024-09`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/request-rates.md) for the provider-specific parameters and requirements.

