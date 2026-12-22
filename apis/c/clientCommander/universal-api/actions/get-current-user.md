# Client Commander: Get Current User

Retrieves the current user from Client Commander.

```
POST https://connect.mindcloud.co/v2/universal/apps/clientCommander/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Client Commander `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/clientCommander/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/clientCommander/actions/get-current-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {}
  })
});

const { success, data } = await response.json();
```



## Response

```json
{
  "success": true,
  "data": [
    {
      "data": {
        "avatarUrl": "https://example.com",
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": "string",
        "lastName": "Chen",
        "role": "string",
        "teams": [
          {
            "id": "string",
            "name": "Ava Chen"
          }
        ]
      },
      "meta": {
        "requestId": "string",
        "timestamp": "string",
        "version": "string"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `data` | object |  |
| `data.avatarUrl` | string |  |
| `data.email` | string |  |
| `data.firstName` | string |  |
| `data.id` | string |  |
| `data.lastName` | string |  |
| `data.role` | string |  |
| `data.teams` | array<object> |  |
| `data.teams[].id` | string |  |
| `data.teams[].name` | string |  |
| `meta` | object |  |
| `meta.requestId` | string |  |
| `meta.timestamp` | string |  |
| `meta.version` | string |  |

## Native endpoint

Through the native Client Commander API, this operation is `GET /me` (base URL `https://api.clientcommander.com/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

