# Leantime: Get User



```
POST https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Leantime `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/leantime/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `userId` | number | yes | The Leantime user id. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "clientId": 1,
      "createdOn": "string",
      "department": "string",
      "description": {},
      "expires": {},
      "firstname": "Ava",
      "forcePwReset": {},
      "hours": {},
      "id": 1,
      "jobLevel": "string",
      "jobTitle": "string",
      "lastlogin": {},
      "lastname": "Chen",
      "lastpwdChange": {},
      "modified": "string",
      "notifications": 1,
      "password": "string",
      "phone": "string",
      "profileId": "string",
      "pwReset": "string",
      "pwResetCount": {},
      "pwResetExpiration": {},
      "role": "string",
      "session": {},
      "sessiontime": {},
      "settings": {},
      "source": "string",
      "status": "string",
      "twoFAEnabled": 1,
      "twoFASecret": {},
      "username": "Ava Chen",
      "wage": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `clientId` | number |  |
| `createdOn` | string |  |
| `department` | string |  |
| `description` | object |  |
| `expires` | object |  |
| `firstname` | string |  |
| `forcePwReset` | object |  |
| `hours` | object |  |
| `id` | number |  |
| `jobLevel` | string |  |
| `jobTitle` | string |  |
| `lastlogin` | object |  |
| `lastname` | string |  |
| `lastpwdChange` | object |  |
| `modified` | string |  |
| `notifications` | number |  |
| `password` | string |  |
| `phone` | string |  |
| `profileId` | string |  |
| `pwReset` | string |  |
| `pwResetCount` | object |  |
| `pwResetExpiration` | object |  |
| `role` | string |  |
| `session` | object |  |
| `sessiontime` | object |  |
| `settings` | object |  |
| `source` | string |  |
| `status` | string |  |
| `twoFAEnabled` | number |  |
| `twoFASecret` | object |  |
| `username` | string |  |
| `wage` | object |  |

## Native endpoint

Through the native Leantime API, this operation is `POST /` (base URL `{{credentials.workspaceUrl}}/api/jsonrpc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

