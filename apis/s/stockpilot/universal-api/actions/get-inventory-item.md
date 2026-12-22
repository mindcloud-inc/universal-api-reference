# Stockpilot: Get Inventory Item

Retrieves an inventory item from Stockpilot.

```
POST https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-inventory-item/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Stockpilot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-inventory-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stockpilot/actions/get-inventory-item/run', {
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
| `id` | number | no | Inventory item ID Example: `769555`. |
| `sku` | string | no | Inventory SKU Example: `COD-INV-20260401-1738`. |
| `barcode` | string | no | Inventory barcode Example: `5901234123458`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "barcode": "string",
      "id": 1,
      "is_active": true,
      "item_name": "Ava Chen",
      "product_id": 1,
      "quantity": 1,
      "sku": "string",
      "stock_threshold": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `barcode` | string | Inventory barcode |
| `id` | number | Inventory item ID |
| `is_active` | boolean | Whether the item is active |
| `item_name` | string | Inventory item name |
| `product_id` | number | Parent product ID |
| `quantity` | number | Available quantity |
| `sku` | string | Inventory SKU |
| `stock_threshold` | number | Configured stock threshold |

## Native endpoint

Through the native Stockpilot API, this operation is `GET /inventory/get` (base URL `https://api.stockpilot.dev`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-inventory-item.md) for the provider-specific parameters and requirements.

