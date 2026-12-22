# Hiboutik: Get Stock Order

Retrieves a stock order from Hiboutik.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-stock-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hiboutik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-stock-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/get-stock-order/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "details": [
        {}
      ],
      "inventoryInputId": 1,
      "storeId": 1,
      "updatedAt": "string",
      "vendorId": 1,
      "warehouseId": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `details` | array<object> |  |
| `inventoryInputId` | number |  |
| `storeId` | number |  |
| `updatedAt` | string |  |
| `vendorId` | number |  |
| `warehouseId` | number |  |

## Native endpoint

Through the native Hiboutik API, this operation is `GET /inventory_inputs/:inventory_input_id` (base URL `https://mindcloudhiboutik20260402.hiboutik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-stock-order.md) for the provider-specific parameters and requirements.

