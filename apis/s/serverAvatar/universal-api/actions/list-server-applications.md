# ServerAvatar: List Server Applications

Retrieves server applications from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-applications/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-applications/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/list-server-applications/run', {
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
      "applications": {
        "currentPage": 1,
        "data": [
          {
            "active": 1,
            "createdAt": "string",
            "createdByHumans": "string",
            "framework": "string",
            "id": 1,
            "name": "Ava Chen",
            "primaryDomain": "string",
            "serverId": 1,
            "size": 1,
            "ssl": "string",
            "updatedAt": "string"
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
| `applications` | object |  |
| `applications.currentPage` | number |  |
| `applications.data` | array<object> |  |
| `applications.data[].active` | number |  |
| `applications.data[].createdAt` | string |  |
| `applications.data[].createdByHumans` | string |  |
| `applications.data[].framework` | string |  |
| `applications.data[].id` | number |  |
| `applications.data[].name` | string |  |
| `applications.data[].primaryDomain` | string |  |
| `applications.data[].serverId` | number |  |
| `applications.data[].size` | number |  |
| `applications.data[].ssl` | string |  |
| `applications.data[].updatedAt` | string |  |
| `applications.firstPageUrl` | string |  |
| `applications.from` | number |  |
| `applications.lastPage` | number |  |
| `applications.lastPageUrl` | string |  |
| `applications.links` | array<object> |  |
| `applications.links[].active` | boolean |  |
| `applications.links[].label` | string |  |
| `applications.links[].url` | string |  |
| `applications.nextPageUrl` | string |  |
| `applications.path` | string |  |
| `applications.perPage` | number |  |
| `applications.prevPageUrl` | string |  |
| `applications.to` | number |  |
| `applications.total` | number |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/applications` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-server-applications.md) for the provider-specific parameters and requirements.

