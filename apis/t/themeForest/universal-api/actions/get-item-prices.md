# Themeforest: Get Item Prices

Retrieves license prices for an Envato item.

```
POST https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-item-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Themeforest `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-item-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "itemId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/themeForest/actions/get-item-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "itemId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `itemId` | number | yes | Envato item ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "item_id": 1,
      "prices": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `item_id` | number | Envato item ID. |
| `prices` | array<object> | Available item prices. |

## Native endpoint

Through the native Themeforest API, this operation is `GET /v1/market/item-prices::item_id.json` (base URL `https://api.envato.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-prices.md) for the provider-specific parameters and requirements.

