# Unleashed: Update Sales Shipment

Updates an existing sales shipment in Unleashed.

```
POST https://connect.mindcloud.co/v2/universal/apps/unleashed/actions/update-sales-shipment/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Unleashed `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/unleashed/actions/update-sales-shipment/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "salesShipmentGuid": "string",
    "guid": "string",
    "shipmentStatus": "string",
    "salesShipmentLines[].product.productCode": "string",
    "salesShipmentLines[].shipmentQty": 1,
    "salesShipmentLines[].salesOrderLineNumber": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/unleashed/actions/update-sales-shipment/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "salesShipmentGuid": "string",
      "guid": "string",
      "shipmentStatus": "string",
      "salesShipmentLines[].product.productCode": "string",
      "salesShipmentLines[].shipmentQty": 1,
      "salesShipmentLines[].salesOrderLineNumber": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `salesShipmentGuid` | string | yes | The Unleashed sales shipment GUID. |
| `guid` | string | yes | Unique identifier for the sales shipment. |
| `shipmentStatus` | string | yes | Shipment status for the sales shipment. |
| `comments` | string | no | Comments for the sales shipment. |
| `salesShipmentLines[].guid` | string | no | Existing shipment line GUID for updates. |
| `salesShipmentLines[].product.productCode` | string | yes | Product code for the sales shipment line. |
| `salesShipmentLines[].shipmentQty` | number | yes | Shipment quantity for the sales shipment line. |
| `salesShipmentLines[].salesOrderLineNumber` | number | yes | Sales order line number for the shipment line. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "comments": "string",
      "createdOn": "string",
      "customer": {},
      "dispatchDate": "string",
      "guid": "string",
      "lastModifiedOn": "string",
      "orderGuid": "string",
      "orderNumber": "string",
      "salesShipmentLines": [
        {}
      ],
      "shipmentNumber": "string",
      "shipmentStatus": "string",
      "shipmentStatusEnum": 1,
      "shippingCompany": "string",
      "totalCommercialValue": 1,
      "trackingNumber": "string",
      "warehouse": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `comments` | string |  |
| `createdOn` | string |  |
| `customer` | object |  |
| `dispatchDate` | string |  |
| `guid` | string |  |
| `lastModifiedOn` | string |  |
| `orderGuid` | string |  |
| `orderNumber` | string |  |
| `salesShipmentLines` | array<object> |  |
| `shipmentNumber` | string |  |
| `shipmentStatus` | string |  |
| `shipmentStatusEnum` | number |  |
| `shippingCompany` | string |  |
| `totalCommercialValue` | number |  |
| `trackingNumber` | string |  |
| `warehouse` | object |  |

## Native endpoint

Through the native Unleashed API, this operation is `PUT /SalesShipments/:salesShipmentGuid` (base URL `https://api.unleashedsoftware.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-sales-shipment.md) for the provider-specific parameters and requirements.

