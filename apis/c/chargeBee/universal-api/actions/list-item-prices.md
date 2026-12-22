# ChargeBee: List Item Prices

Retrieves item prices from ChargeBee.

```
POST https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-item-prices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ChargeBee `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-item-prices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/chargeBee/actions/list-item-prices/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "currency_code": "string",
      "id": "string",
      "item_id": "string",
      "name": "Ava Chen",
      "object": "string",
      "period_unit": "string",
      "price": 1,
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `currency_code` | string |  |
| `id` | string |  |
| `item_id` | string |  |
| `name` | string |  |
| `object` | string |  |
| `period_unit` | string |  |
| `price` | number |  |
| `status` | string |  |

## Native endpoint

Through the native ChargeBee API, this operation is `GET item_prices` (base URL `https://{{credentials.baseUrl}}.chargebee.com/api/v2/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-item-prices.md) for the provider-specific parameters and requirements.

