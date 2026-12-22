# ServiceTitan: Get GL Account Types

Retrieves General Ledger account types that match the given criteria

```
GET https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-account-types
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and pass a ServiceTitan `connectionId` ([setup](../authentication.md)).

## Example request

```bash
curl -X GET "https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-account-types?connectionId=$CONNECTION_ID" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY"
```

```js
const params = new URLSearchParams({
  connectionId
});

const response = await fetch(`https://connect.mindcloud.co/v1/universal/servicetitan/latest/actions/get-gl-account-types?${params}`, {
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
| `ids` | string | no | Comma-delimited list of account type IDs, maximum 50 items |
| `names` | string | no | Comma-delimited list of account type names, maximum 50 items |
| `active` | list<string> | no | What kind of items should be returned (only active items will be returned by default) |

## Response

```json
{
  "success": true,
  "data": [
    {
      "active": true,
      "createdOn": "string",
      "id": 1,
      "modifiedOn": "string",
      "name": "Ava Chen",
      "parentTypeId": {}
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
| `id` | number |  |
| `modifiedOn` | string |  |
| `name` | string |  |
| `parentTypeId` | object |  |

## Native endpoint

Through the native ServiceTitan API, this operation is `GET accounting/v2/tenant/{{credentials.tenant}}/gl-accounts/types` (base URL `https://{{credentials.baseUrl}}/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-gl-account-types.md) for the provider-specific parameters and requirements.

