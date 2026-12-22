# Modern Treasury: List Virtual Accounts

Retrieves virtual accounts from Modern Treasury.

```
POST https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-virtual-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modern Treasury `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-virtual-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-virtual-accounts/run', {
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
      "accountDetails": [
        {}
      ],
      "counterpartyId": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "discardedAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "internalAccountId": "string",
      "liveMode": true,
      "name": "Ava Chen",
      "object": "string",
      "routingDetails": [
        {}
      ],
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountDetails` | array<object> |  |
| `counterpartyId` | string |  |
| `createdAt` | date |  |
| `description` | string |  |
| `discardedAt` | date |  |
| `id` | string |  |
| `internalAccountId` | string |  |
| `liveMode` | boolean |  |
| `name` | string |  |
| `object` | string |  |
| `routingDetails` | array<object> |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Modern Treasury API, this operation is `GET /virtual_accounts` (base URL `https://app.moderntreasury.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-virtual-accounts.md) for the provider-specific parameters and requirements.

