# Faire: Get product inventory by SKUs



```
POST https://connect.mindcloud.co/v2/universal/apps/Faire/actions/get-product-inventory-by-skus/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Faire `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/Faire/actions/get-product-inventory-by-skus/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/Faire/actions/get-product-inventory-by-skus/run', {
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
| `skus` | string | no | Comma-separated product variant SKUs. Accepts multiple values in one string, delimited by `&skus=`. Example: `SKU`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "response": [
        {
          "response": {
            "inventories": {
              "PMC63": {
                "available_quantity": {
                  "quantity": 1,
                  "type": "string"
                },
                "committed_quantity": {
                  "quantity": 1,
                  "type": "string"
                },
                "on_hand_quantity": {
                  "quantity": 1,
                  "type": "string"
                }
              }
            }
          }
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `response[].response.inventories.PMC63.available_quantity.quantity` | number |  |
| `response[].response.inventories.PMC63.available_quantity.type` | string |  |
| `response[].response.inventories.PMC63.committed_quantity.quantity` | number |  |
| `response[].response.inventories.PMC63.committed_quantity.type` | string |  |
| `response[].response.inventories.PMC63.on_hand_quantity.quantity` | number |  |
| `response[].response.inventories.PMC63.on_hand_quantity.type` | string |  |

## Native endpoint

Through the native Faire API, this operation is `GET product-inventory/by-skus?skus=:skus` (base URL `https://www.faire.com/external-api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-product-inventory-by-skus.md) for the provider-specific parameters and requirements.

