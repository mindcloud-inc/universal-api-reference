# XPS Ship: Retrieve Shipment

Retrieves a shipment from XPS Ship.

```
POST https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XPS Ship `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "bookNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xPSShip/actions/retrieve-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "bookNumber": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `bookNumber` | string | yes | XPS Ship shipment book number. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bookNumber": "string",
      "carrierCode": "string",
      "packageTypeCode": "string",
      "pieces": [
        {}
      ],
      "receiver": {},
      "sender": {},
      "serviceCode": "string",
      "shipmentDate": "string",
      "totalShippingCost": 1,
      "trackingNumber": "string",
      "trackingNumbers": [
        "string"
      ],
      "voided": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bookNumber` | string |  |
| `carrierCode` | string |  |
| `packageTypeCode` | string |  |
| `pieces` | array<object> |  |
| `receiver` | object |  |
| `sender` | object |  |
| `serviceCode` | string |  |
| `shipmentDate` | string |  |
| `totalShippingCost` | number |  |
| `trackingNumber` | string |  |
| `trackingNumbers` | array<string> |  |
| `voided` | boolean |  |

## Native endpoint

Through the native XPS Ship API, this operation is `GET /restapi/v1/customers/:customerId/shipments/:bookNumber` (base URL `https://xpsshipper.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/retrieve-shipment.md) for the provider-specific parameters and requirements.

