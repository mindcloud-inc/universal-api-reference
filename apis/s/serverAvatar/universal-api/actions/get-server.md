# ServerAvatar: Get Server

Retrieves a server from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server/run', {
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
      "server": {
        "agentStatus": "string",
        "agentVersion": "string",
        "arch": "string",
        "cores": 1,
        "databaseType": "string",
        "filemanagerSlug": "string",
        "hostname": "Ava Chen",
        "id": 1,
        "ip": "string",
        "name": "Ava Chen",
        "operatingSystem": "string",
        "organizationId": 1,
        "phpCliVersion": "string",
        "phpmyadminSlug": "string",
        "phpVersions": [
          "string"
        ],
        "providerName": "Ava Chen",
        "redisPassword": "string",
        "sshPort": 1,
        "sshStatus": "string",
        "timezone": "string",
        "version": "string",
        "webServer": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `server` | object |  |
| `server.agentStatus` | string |  |
| `server.agentVersion` | string |  |
| `server.arch` | string |  |
| `server.cores` | number |  |
| `server.databaseType` | string |  |
| `server.filemanagerSlug` | string |  |
| `server.hostname` | string |  |
| `server.id` | number |  |
| `server.ip` | string |  |
| `server.name` | string |  |
| `server.operatingSystem` | string |  |
| `server.organizationId` | number |  |
| `server.phpCliVersion` | string |  |
| `server.phpmyadminSlug` | string |  |
| `server.phpVersions` | array<string> |  |
| `server.providerName` | string |  |
| `server.redisPassword` | string |  |
| `server.sshPort` | number |  |
| `server.sshStatus` | string |  |
| `server.timezone` | string |  |
| `server.version` | string |  |
| `server.webServer` | string |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-server.md) for the provider-specific parameters and requirements.

