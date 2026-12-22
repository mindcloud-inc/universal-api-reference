# Zoho Inventory: Get Shipment Order

Retrieves a shipment order from Zoho Inventory.

```
POST https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-shipment-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zoho Inventory `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-shipment-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "shipmentOrderId": "string",
    "organizationId": "{{credentials.organizationId}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoInventory/actions/get-shipment-order/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "shipmentOrderId": "string",
      "organizationId": "{{credentials.organizationId}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shipmentOrderId` | string | yes | The Zoho Inventory shipmentorder_id for the shipment order. |
| `organizationId` | string | yes | Zoho Inventory organization ID to run this request against. Default: `{{credentials.organizationId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "created_time": "string",
      "customer_id": "string",
      "customer_name": "Ava Chen",
      "date": "string",
      "delivery_method": "string",
      "last_modified_time": "string",
      "line_items": [
        {}
      ],
      "notes": "string",
      "packages": [
        {}
      ],
      "salesorder_id": "string",
      "salesorder_number": "string",
      "shipment_id": "string",
      "shipment_number": "string",
      "status": "string",
      "total": 1,
      "tracking_number": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `created_time` | string |  |
| `customer_id` | string |  |
| `customer_name` | string |  |
| `date` | string |  |
| `delivery_method` | string |  |
| `last_modified_time` | string |  |
| `line_items` | array<object> |  |
| `notes` | string |  |
| `packages` | array<object> |  |
| `salesorder_id` | string |  |
| `salesorder_number` | string |  |
| `shipment_id` | string |  |
| `shipment_number` | string |  |
| `status` | string |  |
| `total` | number |  |
| `tracking_number` | string |  |

## Native endpoint

Through the native Zoho Inventory API, this operation is `GET /shipmentorders/:shipmentorder_id` (base URL `{{credentials.accessTokenRequest.api_domain}}/inventory/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-shipment-order.md) for the provider-specific parameters and requirements.

