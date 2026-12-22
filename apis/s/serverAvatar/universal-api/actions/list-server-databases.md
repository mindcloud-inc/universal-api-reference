# ServerAvatar: List Server Databases

Retrieves server databases from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-databases/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-databases/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-databases/run', {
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
      "databases": {
        "currentPage": 1,
        "data": [
          {
            "agentStatus": "string",
            "automaticBackup": 1,
            "countryCode": "string",
            "createdAt": "string",
            "createdByHumans": "string",
            "databaseType": "string",
            "deletedAt": "string",
            "host": "string",
            "id": 1,
            "name": "Ava Chen",
            "remoteAccess": true,
            "serverId": 1,
            "serverName": "Ava Chen",
            "size": 1,
            "updatedAt": "string",
            "usersCount": 1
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
| `databases` | object |  |
| `databases.currentPage` | number |  |
| `databases.data` | array<object> |  |
| `databases.data[].agentStatus` | string |  |
| `databases.data[].automaticBackup` | number |  |
| `databases.data[].countryCode` | string |  |
| `databases.data[].createdAt` | string |  |
| `databases.data[].createdByHumans` | string |  |
| `databases.data[].databaseType` | string |  |
| `databases.data[].deletedAt` | string |  |
| `databases.data[].host` | string |  |
| `databases.data[].id` | number |  |
| `databases.data[].name` | string |  |
| `databases.data[].remoteAccess` | boolean |  |
| `databases.data[].serverId` | number |  |
| `databases.data[].serverName` | string |  |
| `databases.data[].size` | number |  |
| `databases.data[].updatedAt` | string |  |
| `databases.data[].usersCount` | number |  |
| `databases.firstPageUrl` | string |  |
| `databases.from` | number |  |
| `databases.lastPage` | number |  |
| `databases.lastPageUrl` | string |  |
| `databases.links` | array<object> |  |
| `databases.links[].active` | boolean |  |
| `databases.links[].label` | string |  |
| `databases.links[].url` | string |  |
| `databases.nextPageUrl` | string |  |
| `databases.path` | string |  |
| `databases.perPage` | number |  |
| `databases.prevPageUrl` | string |  |
| `databases.to` | number |  |
| `databases.total` | number |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/databases` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-server-databases.md) for the provider-specific parameters and requirements.

