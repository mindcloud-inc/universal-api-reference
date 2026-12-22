# Modern Treasury: List Internal Accounts

Retrieves internal accounts from Modern Treasury.

```
POST https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Modern Treasury `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/modernTreasury/actions/list-internal-accounts/run', {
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
| `currency` | string | no | Only return internal accounts with this currency. Example: `USD`. |
| `status` | list<string> | no | Only return internal accounts with this status. One of: `0`, `1`, `2`, `3`, `4`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `counterpartyId` | string | no | Only return internal accounts associated with this counterparty. |
| `legalEntityId` | string | no | Only return internal accounts associated with this legal entity. |
| `paymentType` | string | no | Only return internal accounts that can make this type of payment. Example: `ach`. |
| `paymentDirection` | list<string> | no | Only return internal accounts that can originate payments with this direction. One of: `0`, `1`. |
| `externalId` | string | no | Only return internal accounts with this user-defined external ID. |
| `metadata` | string | no | Metadata filter using Modern Treasury's metadata query format. Example: `metadata[Type]=Loan`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "accountCapabilities": {},
      "accountDetails": [
        {}
      ],
      "accountType": "string",
      "createdAt": "2026-05-07T12:00:00.000Z",
      "id": "string",
      "liveMode": true,
      "name": "Ava Chen",
      "object": "string",
      "partyAddress": {},
      "partyName": "Ava Chen",
      "partyType": "string",
      "updatedAt": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accountCapabilities` | object |  |
| `accountDetails` | array<object> |  |
| `accountType` | string |  |
| `createdAt` | date |  |
| `id` | string |  |
| `liveMode` | boolean |  |
| `name` | string |  |
| `object` | string |  |
| `partyAddress` | object |  |
| `partyName` | string |  |
| `partyType` | string |  |
| `updatedAt` | date |  |

## Native endpoint

Through the native Modern Treasury API, this operation is `GET /internal_accounts` (base URL `https://app.moderntreasury.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-internal-accounts.md) for the provider-specific parameters and requirements.

