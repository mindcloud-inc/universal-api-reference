# ServiceTitan: Get GL Accounts

Retrieves General Ledger accounts that match the given criteria

```
POST https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-gl-accounts/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServiceTitan `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-gl-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/servicetitan/actions/get-gl-accounts/run', {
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
| `active` | list<string> | no |  |
| `ids` | string | no | Comma-delimited list of account IDs, maximum 50 items Accepts multiple values as an array. |
| `names` | string | no | Comma-delimited list of account names, maximum 50 items Accepts multiple values in one string. |
| `numbers` | string | no | Comma-delimited list of account numbers, maximum 50 items Accepts multiple values as an array. |
| `types` | string | no | Comma-delimited list of account types, maximum 50 items. Accepts multiple values as an array. |
| `subtypes` | string | no | Comma-delimited list of account subtypes, maximum 50 items Accepts multiple values as an array. |
| `description` | string | no | A substring that must be contained in the account description |
| `source` | list<string> | no | Account source Values: [Undefined, AccountingSystem, ManuallyCreated, PublicApi] |
| `modifiedBefore` | string | no | Return items modified before certain date/time (in UTC) |
| `modifiedOnOrAfter` | string | no | Return items modified on or after certain date/time (in UTC) |
| `createdBefore` | string | no | Return items created before certain date/time (in UTC) |
| `createdOnOrAfter` | string | no | Return items created on or after certain date/time (in UTC) |
| `isIntacctGroup` | boolean | no | Set to true to retrieve Intacct group accounts only |
| `isIntacctBankAccount` | boolean | no | Set to true to retrieve Intacct bank accounts only |
| `includeTotal` | boolean | no | Whether total count should be returned |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdOn": "string",
      "defaultAccountType": {},
      "description": "string",
      "externalId": {},
      "id": 1,
      "isIntacctBankAccount": true,
      "isIntacctGlGroup": true,
      "isIntacctGroup": true,
      "modifiedOn": "string",
      "name": "Ava Chen",
      "number": "string",
      "source": "string",
      "subtype": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `createdOn` | string |  |
| `defaultAccountType` | object |  |
| `description` | string |  |
| `externalId` | object |  |
| `id` | number |  |
| `isIntacctBankAccount` | boolean |  |
| `isIntacctGlGroup` | boolean |  |
| `isIntacctGroup` | boolean |  |
| `modifiedOn` | string |  |
| `name` | string |  |
| `number` | string |  |
| `source` | string |  |
| `subtype` | string |  |
| `type` | string |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-gl-accounts.md) for the provider-specific parameters and requirements.

