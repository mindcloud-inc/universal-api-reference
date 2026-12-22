# Mighty Networks: Get Current User

Retrieves the current user from Mighty Networks.

```
POST https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Mighty Networks `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "networkId": "{{credentials.networkId}}"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mightyNetworks/actions/get-current-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "networkId": "{{credentials.networkId}}"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `networkId` | string | yes | The Mighty Networks network ID or subdomain for the request path. Default: `{{credentials.networkId}}`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "network": {
        "createdAt": "2026-05-07T12:00:00.000Z",
        "description": "string",
        "id": 1,
        "purpose": "string",
        "subdomain": "string",
        "subtitle": "string",
        "title": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      },
      "user": {
        "admin": true,
        "createdAt": "2026-05-07T12:00:00.000Z",
        "email": "ava@example.com",
        "id": 1,
        "name": "Ava Chen",
        "shortBio": "string",
        "updatedAt": "2026-05-07T12:00:00.000Z"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `network` | object |  |
| `network.createdAt` | date |  |
| `network.description` | string |  |
| `network.id` | number |  |
| `network.purpose` | string |  |
| `network.subdomain` | string |  |
| `network.subtitle` | string |  |
| `network.title` | string |  |
| `network.updatedAt` | date |  |
| `user` | object |  |
| `user.admin` | boolean |  |
| `user.createdAt` | date |  |
| `user.email` | string |  |
| `user.id` | number |  |
| `user.name` | string |  |
| `user.shortBio` | string |  |
| `user.updatedAt` | date |  |

## Native endpoint

Through the native Mighty Networks API, this operation is `GET /networks/:network_id/me` (base URL `https://api.mn.co/admin/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

