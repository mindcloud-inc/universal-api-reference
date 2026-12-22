# CINCEL: List User Teams



```
POST https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-user-teams/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a CINCEL `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`), [sorting](../sorting.md) (`sort`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-user-teams/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "user": 1
  },
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/cINCEL/actions/list-user-teams/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "user": 1
    },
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
| `user` | number | yes | User ID whose teams should be listed. |
| `includeDeleted` | boolean | no | Include deleted teams when true. |
| `nameLike` | string | no | Filter teams by partial name. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "createdAt": "string",
      "deletedAt": {},
      "emoji": {},
      "isDefaultTeam": true,
      "logo": "string",
      "name": "Ava Chen",
      "role": "string",
      "updatedAt": "string",
      "uuid": "string",
      "workspace": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `createdAt` | string |  |
| `deletedAt` | object |  |
| `emoji` | object |  |
| `isDefaultTeam` | boolean |  |
| `logo` | string |  |
| `name` | string |  |
| `role` | string |  |
| `updatedAt` | string |  |
| `uuid` | string |  |
| `workspace` | object |  |

## Native endpoint

Through the native CINCEL API, this operation is `GET /users/:user/teams` (base URL `https://api.cincel.digital/v3`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-user-teams.md) for the provider-specific parameters and requirements.

