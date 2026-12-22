# Turis: Add Products to Order

Adds products to a Turis order.

```
POST https://connect.mindcloud.co/v2/universal/apps/turis/actions/add-products-to-order/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Turis `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/turis/actions/add-products-to-order/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/turis/actions/add-products-to-order/run', {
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
      "casesCount": 1,
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": 1,
      "itemsCount": 1,
      "recEquiv": 1,
      "showRecEquiv": true,
      "status": "string",
      "type": "string",
      "uniqueId6": "string",
      "vat": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `casesCount` | number |  |
| `createdAt` | date |  |
| `id` | number |  |
| `itemsCount` | number |  |
| `recEquiv` | number |  |
| `showRecEquiv` | boolean |  |
| `status` | string |  |
| `type` | string |  |
| `uniqueId6` | string |  |
| `vat` | number |  |

## Native endpoint

Through the native Turis API, this operation is `POST /api/public/v1/orders/:orderId/products/add` (base URL `https://{{credentials.tenant}}.turis.app`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/add-products-to-order.md) for the provider-specific parameters and requirements.

