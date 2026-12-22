# Tiliter: Update Store Stock

Updates store stock in the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/update-store-stock/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/update-store-stock/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "storeId": "string",
    "stockStates[]": [
      {}
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/update-store-stock/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "storeId": "string",
      "stockStates[]": [{}]
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `storeId` | string | yes |  |
| `stockStates[]` | array<object> | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "invalidProductIds": [
        "string"
      ],
      "productStockStates": [
        {
          "productId": "string",
          "stockState": "string"
        }
      ],
      "updatedProductIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `invalidProductIds` | array |  |
| `productStockStates` | array<object> |  |
| `productStockStates[].productId` | string |  |
| `productStockStates[].stockState` | string |  |
| `updatedProductIds` | array<string> |  |
| `updatedProductIds[]` | string |  |

## Native endpoint

Through the native Tiliter API, this operation is `PUT /stores/:store_id/stock` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/update-store-stock.md) for the provider-specific parameters and requirements.

