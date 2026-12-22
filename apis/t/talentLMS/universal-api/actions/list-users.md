# TalentLMS: List Users

Retrieves users from a TalentLMS domain.

```
POST https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a TalentLMS `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-users/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/talentLMS/actions/list-users/run', {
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
| `pageNumber` | number | no | Page number for paginated results (starts at 1). |
| `pageSize` | number | no | Number of records per page (max 100). Default: `10`. |
| `login` | string | no | Filter users by exact login. |
| `email` | string | no | Filter users by exact email. |
| `customFieldValue` | string | no | Filter users by custom field value. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": {},
      "email": "ava@example.com",
      "id": 1,
      "lastLogin": "string",
      "lastUpdated": "string",
      "login": "string",
      "name": "Ava Chen",
      "registration": "string",
      "status": "string",
      "surname": "Ava Chen",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | object |  |
| `email` | string |  |
| `id` | number |  |
| `lastLogin` | string |  |
| `lastUpdated` | string |  |
| `login` | string |  |
| `name` | string |  |
| `registration` | string |  |
| `status` | string |  |
| `surname` | string |  |
| `type` | string |  |

## Native endpoint

Through the native TalentLMS API, this operation is `GET /users` (base URL `https://{{credentials.domain}}.talentlms.com/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

