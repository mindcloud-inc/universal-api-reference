# CoinGate: List Ledger Accounts

Retrieves ledger accounts from your CoinGate account.

```
POST https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-ledger-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CoinGate `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-ledger-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/coinGate/actions/list-ledger-accounts/run', {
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
      "accounts": [
        {
          "id": "string"
        }
      ],
      "currentPage": 1,
      "perPage": 1,
      "totalAccounts": 1,
      "totalPages": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accounts[].id` | string |  |
| `currentPage` | number |  |
| `perPage` | number |  |
| `totalAccounts` | number |  |
| `totalPages` | number |  |

## Native endpoint

Through the native CoinGate API, this operation is `GET /ledger/accounts` (base URL `https://api.coingate.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-ledger-accounts.md) for the provider-specific parameters and requirements.

