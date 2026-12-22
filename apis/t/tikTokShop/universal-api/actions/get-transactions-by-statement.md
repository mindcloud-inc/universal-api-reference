# TikTok Shop: Get Transactions by Statement



```
POST https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-transactions-by-statement/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikTok Shop `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-transactions-by-statement/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "statement_id": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-transactions-by-statement/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "statement_id": "string"
    },
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `shop_cipher` | string | no |  |
| `statement_id` | string | yes |  |
| `sort_field` | string | no | Default: `order_create_time`. |
| `version` | string | no | Default: `202501`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "createTime": 1,
      "currency": "string",
      "status": "string",
      "payableAmount": "string",
      "totalReserveAmount": "string",
      "totalSettlementAmount": "string",
      "totalSettlementBreakdown": {},
      "transactions": [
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
| `id` | string |  |
| `createTime` | number |  |
| `currency` | string |  |
| `status` | string |  |
| `payableAmount` | string |  |
| `totalReserveAmount` | string |  |
| `totalSettlementAmount` | string |  |
| `totalSettlementBreakdown` | object |  |
| `transactions` | array<object> |  |

## Native endpoint

Through the native TikTok Shop API, this operation is `GET finance/:version/statements/:statement_id/statement_transactions` (base URL `https://open-api.tiktokglobalshop.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-transactions-by-statement.md) for the provider-specific parameters and requirements.

