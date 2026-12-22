# ServerAvatar: List Application Users

Retrieves application users from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-application-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-application-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "organization": "string",
    "server": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-application-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "organization": "string",
      "server": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `organization` | string | yes |  |
| `server` | string | yes |  |

## Response

```json
{
  "success": true,
  "data": [
    {
      "systemUsers": {
        "currentPage": 1,
        "data": [
          {
            "applications": [
              {}
            ],
            "createdAt": "string",
            "deletedAt": "string",
            "group": "string",
            "id": 1,
            "password": "string",
            "publicKey": "string",
            "rootAccess": 1,
            "serverId": 1,
            "sshAccess": true,
            "updatedAt": "string",
            "username": "Ava Chen"
          }
        ],
        "firstPageUrl": "https://example.com",
        "from": 1,
        "lastPage": 1,
        "lastPageUrl": "https://example.com",
        "links": [
          {
            "active": true,
            "label": "https://example.com",
            "url": "https://example.com"
          }
        ],
        "nextPageUrl": "https://example.com",
        "path": "string",
        "perPage": 1,
        "prevPageUrl": "https://example.com",
        "to": 1,
        "total": 1
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `systemUsers` | object |  |
| `systemUsers.currentPage` | number |  |
| `systemUsers.data` | array<object> |  |
| `systemUsers.data[].applications` | array<object> |  |
| `systemUsers.data[].createdAt` | string |  |
| `systemUsers.data[].deletedAt` | string |  |
| `systemUsers.data[].group` | string |  |
| `systemUsers.data[].id` | number |  |
| `systemUsers.data[].password` | string |  |
| `systemUsers.data[].publicKey` | string |  |
| `systemUsers.data[].rootAccess` | number |  |
| `systemUsers.data[].serverId` | number |  |
| `systemUsers.data[].sshAccess` | boolean |  |
| `systemUsers.data[].updatedAt` | string |  |
| `systemUsers.data[].username` | string |  |
| `systemUsers.firstPageUrl` | string |  |
| `systemUsers.from` | number |  |
| `systemUsers.lastPage` | number |  |
| `systemUsers.lastPageUrl` | string |  |
| `systemUsers.links` | array<object> |  |
| `systemUsers.links[].active` | boolean |  |
| `systemUsers.links[].label` | string |  |
| `systemUsers.links[].url` | string |  |
| `systemUsers.nextPageUrl` | string |  |
| `systemUsers.path` | string |  |
| `systemUsers.perPage` | number |  |
| `systemUsers.prevPageUrl` | string |  |
| `systemUsers.to` | number |  |
| `systemUsers.total` | number |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/system-users` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-application-users.md) for the provider-specific parameters and requirements.

