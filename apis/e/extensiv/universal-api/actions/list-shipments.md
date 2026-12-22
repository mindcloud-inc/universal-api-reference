# Extensiv Order Manager: List Shipments

Retrieves shipments from Extensiv Order Manager.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-shipments/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv Order Manager `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-shipments/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv/actions/list-shipments/run', {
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
| `batchNumber` | string | no |  |
| `city` | string | no |  |
| `country` | string | no |  |
| `deliveryStatus` | list<string> | no |  |
| `orderId[]` | array<number> | no |  |
| `orderNumber[]` | array<string> | no |  |
| `recipient` | string | no |  |
| `salesChannelId` | number | no |  |
| `shipmentCreatedFromDate` | string | no |  |
| `shipmentCreatedToDate` | string | no |  |
| `shipmentFromDate` | string | no |  |
| `shipmentId[]` | array<number> | no |  |
| `shipmentToDate` | string | no |  |
| `shippingProviderId` | number | no |  |
| `state` | string | no |  |
| `trackingNumber` | string | no |  |
| `warehouseId` | number | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deliveryStatus": "string",
      "orderId": 1,
      "orderNumber": "string",
      "shipDate": "2026-05-07T12:00:00.000Z",
      "shipmentId": 1,
      "trackingNumber": "string",
      "warehouseId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deliveryStatus` | string | Delivery status. |
| `orderId` | number | Order identifier. |
| `orderNumber` | string | Order number. |
| `shipDate` | date | Shipment date. |
| `shipmentId` | number | Shipment identifier. |
| `trackingNumber` | string | Carrier tracking number. |
| `warehouseId` | number | Warehouse identifier. |

## Native endpoint

Through the native Extensiv Order Manager API, this operation is `GET /v1/shipments` (base URL `https://api.skubana.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-shipments.md) for the provider-specific parameters and requirements.

