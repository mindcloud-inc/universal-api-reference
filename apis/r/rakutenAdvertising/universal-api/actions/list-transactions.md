# Rakuten Advertising: List transactions

Retrieves transactions from Rakuten Advertising.

```
POST https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Rakuten Advertising `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rakutenAdvertising/actions/list-transactions/run', {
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
      "advertiserId": "string",
      "amount": 1,
      "commission": 1,
      "currency": "string",
      "orderId": "string",
      "processDate": "2026-05-07T12:00:00.000Z",
      "sku": "string",
      "transactionDate": "2026-05-07T12:00:00.000Z",
      "transactionId": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `advertiserId` | string |  |
| `amount` | number |  |
| `commission` | number |  |
| `currency` | string |  |
| `orderId` | string |  |
| `processDate` | date |  |
| `sku` | string |  |
| `transactionDate` | date |  |
| `transactionId` | string |  |
| `type` | string |  |

## Native endpoint

Through the native Rakuten Advertising API, this operation is `GET /events/1.0/transactions` (base URL `https://api.linksynergy.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transactions.md) for the provider-specific parameters and requirements.

