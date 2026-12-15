# ServiceTitan: Get GL Accounts



```
GET https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-accounts
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-accounts?connectionId=$CONNECTION_ID&limit=25&offset=0" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId,
  limit: '25',
  offset: '0'
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-accounts?${params}`, {
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`
  }
});

const { success, data } = await response.json();
```

## Inputs

Arguments are sent as query string parameters ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `active` | list<string> | no |  |
| `ids` | string | no | Accepts multiple values as an array. |
| `names` | string | no | Accepts multiple values in one string. |
| `numbers` | string | no | Accepts multiple values as an array. |
| `types` | string | no | Comma-delimited list of account types, maximum 50 items. Accepts multiple values as an array. |
| `subtypes` | string | no | Comma-delimited list of account subtypes, maximum 50 items Accepts multiple values as an array. |
| `description` | string | no | A substring that must be contained in the account description |
| `source` | string | no | Account source Values: [Undefined, AccountingSystem, ManuallyCreated, PublicApi] |
| `modifiedBefore` | string | no | Return items modified before certain date/time (in UTC) |
| `modifiedOnOrAfter` | string | no | Return items modified on or after certain date/time (in UTC) |
| `createdBefore` | string | no | Return items created before certain date/time (in UTC) |
| `createdOnOrAfter` | string | no | Return items created on or after certain date/time (in UTC) |
| `isIntacctGroup` | boolean | no | Set to true to retrieve Intacct group accounts only |
| `isIntacctBankAccount` | boolean | no | Set to true to retrieve Intacct bank accounts only |
| `includeTotal` | boolean | no | Whether total count should be returned |

## Response

The response envelope is `{ "success": true, "data": [...], "meta": {} }`. The `data` schema for this action is dynamic; it mirrors what the native ServiceTitan API returns.

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/get-gl-accounts.md) for the provider-specific parameters and requirements.

