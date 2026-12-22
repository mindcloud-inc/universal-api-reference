# Botbaba: Update Product Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Botbaba `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-inventory/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": 1,
    "inventoryDetails[]": [
      {}
    ],
    "inventoryDetails[].sku": "string",
    "inventoryDetails[].qty": 1,
    "inventoryDetails[].type": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botbaba/actions/update-product-inventory/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": 1,
      "inventoryDetails[]": [{}],
      "inventoryDetails[].sku": "string",
      "inventoryDetails[].qty": 1,
      "inventoryDetails[].type": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | number | yes | Bot identifier. |
| `inventoryDetails[]` | array<object> | yes | Inventory detail rows. |
| `inventoryDetails[].sku` | string | yes | Product SKU. |
| `inventoryDetails[].qty` | number | yes | Inventory quantity delta. |
| `inventoryDetails[].type` | string | yes | Inventory adjustment type. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "message": "string",
      "status": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `message` | string |  |
| `status` | boolean |  |

## Native endpoint

Through the native Botbaba API, this operation is `POST /api/EditProductInventory` (base URL `https://app.botbaba.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-product-inventory.md) for the provider-specific parameters and requirements.

