# ServerAvatar: Get Server Status

Retrieves server status from ServerAvatar.

```
POST https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-status/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a ServerAvatar `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-status/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/serverAvatar/actions/get-server-status/run', {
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
      "configurationInPercentage": 1,
      "key": "string",
      "label": "string",
      "record": [
        {
          "key": "string",
          "label": "string",
          "percentage": 1,
          "status": "string"
        }
      ],
      "server": {
        "arch": "string",
        "cloudProviderId": "string",
        "cores": 1,
        "hostname": "Ava Chen",
        "id": 1,
        "ip": "string",
        "name": "Ava Chen",
        "operatingSystem": "string",
        "organizationId": 1,
        "providerName": "Ava Chen",
        "serverInstanceId": 1,
        "version": "string"
      },
      "status": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `configurationInPercentage` | number |  |
| `key` | string |  |
| `label` | string |  |
| `record` | array<object> |  |
| `record[].key` | string |  |
| `record[].label` | string |  |
| `record[].percentage` | number |  |
| `record[].status` | string |  |
| `server` | object |  |
| `server.arch` | string |  |
| `server.cloudProviderId` | string |  |
| `server.cores` | number |  |
| `server.hostname` | string |  |
| `server.id` | number |  |
| `server.ip` | string |  |
| `server.name` | string |  |
| `server.operatingSystem` | string |  |
| `server.organizationId` | number |  |
| `server.providerName` | string |  |
| `server.serverInstanceId` | number |  |
| `server.version` | string |  |
| `status` | string |  |

## Native endpoint

Through the native ServerAvatar API, this operation is `GET /organizations/{{organization}}/servers/{{server}}/status` (base URL `https://api.serveravatar.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-server-status.md) for the provider-specific parameters and requirements.

