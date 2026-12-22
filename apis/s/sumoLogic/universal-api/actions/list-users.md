# Sumo Logic: List Users

Retrieves users from your Sumo Logic organization.

```
POST https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Sumo Logic `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [filtering](../filtering.md) (`where`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sumoLogic/actions/list-users/run', {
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
| `email` | string | no | Find a user with the given email address. |
| `includeServiceAccounts` | boolean | no | Include service accounts while listing users within the organization. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "2026-05-07T12:00:00.000Z",
      "createdBy": "string",
      "email": "ava@example.com",
      "firstName": "Ava",
      "id": "string",
      "isActive": true,
      "isLocked": true,
      "isMfaEnabled": true,
      "lastLoginTimestamp": "2026-05-07T12:00:00.000Z",
      "lastName": "Chen",
      "modifiedAt": "2026-05-07T12:00:00.000Z",
      "modifiedBy": "string",
      "roleIds": [
        "string"
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | date |  |
| `createdBy` | string |  |
| `email` | string |  |
| `firstName` | string |  |
| `id` | string |  |
| `isActive` | boolean |  |
| `isLocked` | boolean |  |
| `isMfaEnabled` | boolean |  |
| `lastLoginTimestamp` | date |  |
| `lastName` | string |  |
| `modifiedAt` | date |  |
| `modifiedBy` | string |  |
| `roleIds[]` | string |  |

## Native endpoint

Through the native Sumo Logic API, this operation is `GET /v1/users` (base URL `https://api.sumologic.com/api`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

