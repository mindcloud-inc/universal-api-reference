# MarketTime: Get Item Inventory



```
POST https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a MarketTime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/marketTime/actions/get-item-inventory/run', {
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
| `itemId` | number | yes |  |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native MarketTime API returns.

## Native endpoint

Through the native MarketTime API, this operation is `GET /mtpublic/api/v1/:whoAmI/items/inventory/:itemID` (base URL `https://publicapi.markettime.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-item-inventory.md) for the provider-specific parameters and requirements.

