# Extensiv 3PL Warehouse: Update Order Routing

Updates routing details for an order in Extensiv 3PL Warehouse.

```
POST https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-routing/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Extensiv 3PL Warehouse `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-routing/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "orderId": 1,
    "etag": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/extensiv3PLWarehouse/actions/update-order-routing/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "orderId": 1,
      "etag": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `orderId` | list<number> | yes | Extensiv order identifier. |
| `etag` | string | yes | Current routing ETag from the corresponding GET request, used for optimistic concurrency. |
| `isCod` | boolean | no | Whether the shipment uses cash on delivery. |
| `isInsurance` | boolean | no | Whether the shipment is insured. |
| `requiresDeliveryConf` | boolean | no | Whether delivery confirmation is required. |
| `requiresReturnReceipt` | boolean | no | Whether a return receipt is required. |
| `scacCode` | string | no | Standard Carrier Alpha Code. |
| `carrier` | string | no | Carrier name. |
| `mode` | string | no | Carrier service mode. |
| `account` | string | no | Carrier account. |
| `loadNumber` | string | no | Shipment load number. |
| `billOfLading` | string | no | Shipment bill of lading. |
| `trackingNumber` | string | no | Shipment tracking number. |
| `trailerNumber` | string | no | Shipment trailer number. |
| `sealNumber` | string | no | Shipment seal number. |
| `doorNumber` | string | no | Warehouse door number. |
| `pickupDate` | date | no | Scheduled pickup date and time. |
| `notes` | string | no | Routing notes. |
| `numUnits1` | number | no | Primary unit quantity. |
| `numUnits1TypeId` | number | no | Primary unit type identifier. |
| `numUnits2` | number | no | Secondary unit quantity. |
| `numUnits2TypeId` | number | no | Secondary unit type identifier. |
| `totalWeight` | number | no | Total shipment weight. |
| `totalVolume` | number | no | Total shipment volume. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "billOfLading": "string",
      "carrier": "string",
      "mode": "string",
      "scacCode": "string",
      "trackingNumber": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `billOfLading` | string | Bill of lading. |
| `carrier` | string | Routing carrier. |
| `mode` | string | Shipping mode. |
| `scacCode` | string | Carrier SCAC code. |
| `trackingNumber` | string | Tracking number. |

## Native endpoint

Through the native Extensiv 3PL Warehouse API, this operation is `PUT /orders/:order_id/routing` (base URL `{{credentials.connection}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-order-routing.md) for the provider-specific parameters and requirements.

