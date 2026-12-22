# Privy: List Wallet Transactions

Retrieves transactions for a wallet from Privy.

```
POST https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallet-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Privy `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallet-transactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "walletId": "string",
    "chain": "string",
    "asset": "string"
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/privy/actions/list-wallet-transactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "walletId": "string",
      "chain": "string",
      "asset": "string"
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
| `walletId` | string | yes | Privy wallet ID. |
| `chain` | string | yes | Blockchain/network to fetch transactions for. |
| `asset` | string | yes | Asset to fetch transactions for. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `txHash` | string | no | Optional transaction hash filter. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "next_cursor": "string",
      "transactions": [
        {
          "caip2": "string",
          "created_at": 1,
          "id": "string",
          "reference_id": "string",
          "status": "string",
          "transaction_hash": "string",
          "wallet_id": "string"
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
| `next_cursor` | string |  |
| `transactions[].caip2` | string |  |
| `transactions[].created_at` | number |  |
| `transactions[].id` | string |  |
| `transactions[].reference_id` | string |  |
| `transactions[].status` | string |  |
| `transactions[].transaction_hash` | string |  |
| `transactions[].wallet_id` | string |  |

## Native endpoint

Through the native Privy API, this operation is `GET /v1/wallets/{{walletId}}/transactions` (base URL `https://api.privy.io`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-wallet-transactions.md) for the provider-specific parameters and requirements.

