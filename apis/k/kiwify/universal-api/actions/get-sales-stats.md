# Kiwify: Get Sales Stats

Retrieves sales statistics from Kiwify.

```
POST https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sales-stats/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Kiwify `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sales-stats/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/kiwify/actions/get-sales-stats/run', {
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
| `productId` | string | no |  |
| `startDate` | string | no |  |
| `endDate` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "boleto_rate": 1,
      "chargeback_rate": 1,
      "credit_card_approval_rate": 1,
      "refund_rate": 1,
      "total_boleto_generated": 1,
      "total_boleto_paid": 1,
      "total_net_amount": 1,
      "total_sales": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `boleto_rate` | number |  |
| `chargeback_rate` | number |  |
| `credit_card_approval_rate` | number |  |
| `refund_rate` | number |  |
| `total_boleto_generated` | number |  |
| `total_boleto_paid` | number |  |
| `total_net_amount` | number |  |
| `total_sales` | number |  |

## Native endpoint

Through the native Kiwify API, this operation is `GET /v1/stats` (base URL `https://public-api.kiwify.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-sales-stats.md) for the provider-specific parameters and requirements.

