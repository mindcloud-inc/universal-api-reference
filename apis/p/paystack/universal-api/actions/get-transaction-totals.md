# Paystack: Get Transaction Totals



```
POST https://connect.mindcloud.co/v2/universal/apps/paystack/actions/get-transaction-totals/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Paystack `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/paystack/actions/get-transaction-totals/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/paystack/actions/get-transaction-totals/run', {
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
      "pending_transfers": 1,
      "pending_transfers_by_currency": [
        {}
      ],
      "total_transactions": 1,
      "total_volume": 1,
      "total_volume_by_currency": [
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
| `pending_transfers` | number |  |
| `pending_transfers_by_currency` | array<object> |  |
| `total_transactions` | number |  |
| `total_volume` | number |  |
| `total_volume_by_currency` | array<object> |  |

## Native endpoint

Through the native Paystack API, this operation is `GET /transaction/totals` (base URL `https://api.paystack.co`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-transaction-totals.md) for the provider-specific parameters and requirements.

