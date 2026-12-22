# TikTok Shop: Get Statements



```
POST https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-statements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TikTok Shop `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-statements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tikTokShop/actions/get-statements/run', {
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
| `statement_time_ge` | number | no |  |
| `statement_time_lt` | number | no |  |
| `sort_field` | string | no | Default: `statement_time`. |
| `shop_cipher` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "id": "string",
      "paymentId": "string",
      "statementTime": 1,
      "paymentTime": 1,
      "currency": "string",
      "paymentStatus": "string",
      "revenueAmount": "string",
      "netSalesAmount": "string",
      "feeAmount": "string",
      "adjustmentAmount": "string",
      "settlementAmount": "string",
      "shippingCostAmount": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `id` | string |  |
| `paymentId` | string |  |
| `statementTime` | number |  |
| `paymentTime` | number |  |
| `currency` | string |  |
| `paymentStatus` | string |  |
| `revenueAmount` | string |  |
| `netSalesAmount` | string |  |
| `feeAmount` | string |  |
| `adjustmentAmount` | string |  |
| `settlementAmount` | string |  |
| `shippingCostAmount` | string |  |

## Native endpoint

Through the native TikTok Shop API, this operation is `GET finance/202309/statements` (base URL `https://open-api.tiktokglobalshop.com/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-statements.md) for the provider-specific parameters and requirements.

