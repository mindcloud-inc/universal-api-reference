# Modern Treasury: List Ledger Transactions

Retrieves ledger transactions from Modern Treasury.

```
POST https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-ledger-transactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modern Treasury `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-ledger-transactions/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-ledger-transactions/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "effectiveAt": "2026-05-07T12:00:00.000Z",
      "effectiveDate": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "ledgerEntries": [
        {}
      ],
      "liveMode": true,
      "metadata": {},
      "object": "string",
      "postedAt": "2026-05-07T12:00:00.000Z",
      "status": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `description` | string |  |
| `effectiveAt` | date |  |
| `effectiveDate` | date |  |
| `id` | string |  |
| `ledgerEntries` | array<object> |  |
| `liveMode` | boolean |  |
| `metadata` | object |  |
| `object` | string |  |
| `postedAt` | date |  |
| `status` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Modern Treasury API, this operation is `GET /ledger_transactions` (base URL `https://app.moderntreasury.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-ledger-transactions.md) for the provider-specific parameters and requirements.

