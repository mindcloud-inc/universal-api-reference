# Walmart: Get Single Item Inventory by Ship Node

Retrieve the current stock for one SKU at one or multiple ship nodes.

```
POST https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-single-item-inventory-by-ship-node/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Walmart `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-single-item-inventory-by-ship-node/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "sku": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/walmart/actions/get-single-item-inventory-by-ship-node/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "sku": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shipNode` | list<list> | no | The unique ID of the ship node (fulfillment center) whose inventory you want to retrieve. If you omit this parameter, the response includes inventory for every ship node linked to your seller account Example: `e.g. 100009`. |
| `sku` | string | yes | A unique alphanumeric ID you assign to each item. Use the same value in every request that references the item, including your XSD catalog file. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "nodes": [
        {
          "availToSellQty": {
            "amount": 1,
            "unit": "string"
          },
          "inputQty": {
            "amount": 1,
            "unit": "string"
          },
          "inventoryAvailableDate": "string",
          "reservedQty": {
            "amount": 1,
            "unit": "string"
          },
          "shipNode": "string"
        }
      ],
      "sku": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `nodes[].availToSellQty.amount` | number |  |
| `nodes[].availToSellQty.unit` | string |  |
| `nodes[].inputQty.amount` | number |  |
| `nodes[].inputQty.unit` | string |  |
| `nodes[].inventoryAvailableDate` | string |  |
| `nodes[].reservedQty.amount` | number |  |
| `nodes[].reservedQty.unit` | string |  |
| `nodes[].shipNode` | string |  |
| `sku` | string |  |

## Native endpoint

Through the native Walmart API, this operation is `GET /v3/inventories/:sku` (base URL `https://{{credentials.environment}}.walmartapis.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-single-item-inventory-by-ship-node.md) for the provider-specific parameters and requirements.

