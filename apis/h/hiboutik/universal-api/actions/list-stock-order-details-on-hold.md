# Hiboutik: List Stock Order Details on Hold

Retrieves on-hold stock order details from Hiboutik.

```
POST https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-stock-order-details-on-hold/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Hiboutik `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-stock-order-details-on-hold/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hiboutik/actions/list-stock-order-details-on-hold/run', {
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
      "inventoryInputId": 1,
      "productId": 1,
      "quantity": "string",
      "updatedAt": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `inventoryInputId` | number |  |
| `productId` | number |  |
| `quantity` | string |  |
| `updatedAt` | string |  |

## Native endpoint

Through the native Hiboutik API, this operation is `GET /inventory_inputs_on_hold/` (base URL `https://mindcloudhiboutik20260402.hiboutik.com/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-stock-order-details-on-hold.md) for the provider-specific parameters and requirements.

