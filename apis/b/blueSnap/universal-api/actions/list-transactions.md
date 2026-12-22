# BlueSnap: List Transactions

Retrieves transactions from BlueSnap.

```
POST https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BlueSnap `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/blueSnap/actions/list-transactions/run', {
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
| `pagesize` | string | no | Number of results to return. Default: `10`. |
| `gettotal` | boolean | no | Whether to include total results count. Default: `false`. |
| `merchantTransactionId` | string | no | Filter by merchant transaction ID, if supported. |
| `after` | string | no | Return transactions after this transaction ID. |
| `before` | string | no | Return transactions before this transaction ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lastPage": true,
      "totalResults": 1,
      "transactions": [
        {
          "amount": 1,
          "cardTransactionType": "string",
          "currency": "string",
          "processingInfo": {
            "processingStatus": "string"
          },
          "transactionId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastPage` | boolean | Whether this is the last page. |
| `totalResults` | number | Total results count. |
| `transactions[].amount` | number | Transaction amount. |
| `transactions[].cardTransactionType` | string | Card transaction type. |
| `transactions[].currency` | string | Currency. |
| `transactions[].processingInfo.processingStatus` | string | Processing status. |
| `transactions[].transactionId` | string | Transaction ID. |

## Native endpoint

Through the native BlueSnap API, this operation is `GET /transactions` (base URL `https://sandbox.bluesnap.com/services/2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-transactions.md) for the provider-specific parameters and requirements.

