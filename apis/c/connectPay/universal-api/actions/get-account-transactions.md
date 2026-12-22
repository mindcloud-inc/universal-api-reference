# ConnectPay: Get Account Transactions

Retrieves bank account transactions from ConnectPay.

```
POST https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-account-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ConnectPay `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-account-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/connectPay/actions/get-account-transactions/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `accountId` | string | no | ID of the account. |
| `dateFrom` | string | no | Start of the transaction period in YYYY-MM-DD format. |
| `dateTo` | string | no | End of the transaction period in YYYY-MM-DD format. |
| `sortOrder` | string | no | Sorting order of transactions, asc or desc. |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ConnectPay API returns.

## Native endpoint

Through the native ConnectPay API, this operation is `GET /ob/accounts/:accountId/transactions` (base URL `https://api-stage.connectpay.com`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-account-transactions.md) for the provider-specific parameters and requirements.

