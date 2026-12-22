# Order Desk: Get Shipment

Retrieves a shipment from Order Desk.

```
POST https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Order Desk `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": "string",
    "shipmentId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/orderDesk/actions/get-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": "string",
      "shipmentId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | string | yes | Order Desk internal order ID. |
| `shipmentId` | string | yes | Order Desk internal shipment ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "carrierCode": "string",
      "cartShipmentId": "string",
      "cost": "string",
      "dateAdded": "string",
      "dateShipped": "string",
      "id": "string",
      "labelFormat": "string",
      "labelImage": "string",
      "labelShipmentId": "string",
      "orderId": "string",
      "orderItems": {},
      "printStatus": "string",
      "shipmentMethod": "string",
      "source": "string",
      "status": "string",
      "storeId": "string",
      "trackingNumber": "string",
      "trackingUrl": "https://example.com",
      "weight": "string",
      "weightUnit": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `carrierCode` | string |  |
| `cartShipmentId` | string |  |
| `cost` | string |  |
| `dateAdded` | string |  |
| `dateShipped` | string |  |
| `id` | string |  |
| `labelFormat` | string |  |
| `labelImage` | string |  |
| `labelShipmentId` | string |  |
| `orderId` | string |  |
| `orderItems` | object |  |
| `printStatus` | string |  |
| `shipmentMethod` | string |  |
| `source` | string |  |
| `status` | string |  |
| `storeId` | string |  |
| `trackingNumber` | string |  |
| `trackingUrl` | string |  |
| `weight` | string |  |
| `weightUnit` | string |  |

## Native endpoint

Through the native Order Desk API, this operation is `GET /orders/:orderId/shipments/:shipmentId` (base URL `https://app.orderdesk.me/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment.md) for the provider-specific parameters and requirements.

