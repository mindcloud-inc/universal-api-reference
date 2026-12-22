# Lunch Money: Get all accounts synced via Plaid



```
POST https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-all-plaid-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Lunch Money `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-all-plaid-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lunchMoney/actions/get-all-plaid-accounts/run', {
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
      "allowTransactionModifications": true,
      "balance": "string",
      "balanceLastUpdate": "2026-05-07T12:00:00.000Z",
      "currency": "string",
      "dateLinked": "2026-05-07T12:00:00.000Z",
      "displayName": "Ava Chen",
      "id": 1,
      "importStartDate": "2026-05-07T12:00:00.000Z",
      "institutionName": "Ava Chen",
      "lastFetch": "2026-05-07T12:00:00.000Z",
      "lastImport": "2026-05-07T12:00:00.000Z",
      "limit": 1,
      "linkedByName": "https://example.com",
      "mask": "string",
      "name": "Ava Chen",
      "plaidItemId": "string",
      "plaidLastSuccessfulUpdate": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "subtype": "string",
      "toBase": 1,
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allowTransactionModifications` | boolean |  |
| `balance` | string |  |
| `balanceLastUpdate` | date |  |
| `currency` | string |  |
| `dateLinked` | date |  |
| `displayName` | string |  |
| `id` | number |  |
| `importStartDate` | date |  |
| `institutionName` | string |  |
| `lastFetch` | date |  |
| `lastImport` | date |  |
| `limit` | number |  |
| `linkedByName` | string |  |
| `mask` | string |  |
| `name` | string |  |
| `plaidItemId` | string |  |
| `plaidLastSuccessfulUpdate` | date |  |
| `status` | string |  |
| `subtype` | string |  |
| `toBase` | number |  |
| `type` | string |  |

## Native endpoint

Through the native Lunch Money API, this operation is `GET /plaid_accounts` (base URL `https://api.lunchmoney.dev/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-all-plaid-accounts.md) for the provider-specific parameters and requirements.

