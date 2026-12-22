# Aspire: List Users

Creates a new pay code in your Aspire account.

```
POST https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Aspire `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aspire/actions/list-users/run', {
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
| `expand` | string | no |  |
| `filter` | string | no |  |
| `orderBy` | string | no |  |
| `select` | string | no |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "allBranchAccess": true,
      "userID": 1,
      "externalContactReference": "string",
      "contactFirstName": "Ava",
      "contactLastName": "Chen",
      "active": true,
      "userRoles": [
        {
          "roleID": 1,
          "roleName": "Ava Chen"
        }
      ],
      "branchAccess": [
        [
          "string"
        ]
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `allBranchAccess` | boolean |  |
| `userID` | number |  |
| `externalContactReference` | string |  |
| `contactFirstName` | string |  |
| `contactLastName` | string |  |
| `active` | boolean |  |
| `userRoles[].roleID` | number |  |
| `userRoles[].roleName` | string |  |
| `userRoles[]` | array | The roles assigned to this user in Aspire. |
| `branchAccess[]` | array | When allBranchAccess is 'false' a list of individual branch access is provided. |

## Native endpoint

Through the native Aspire API, this operation is `GET Users` (base URL `https://{{credentials.environment}}.youraspire.com/`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

