# Avoma: List Users

Retrieves users from Avoma.

```
POST https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Avoma `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/avoma/actions/list-users/run', {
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
      "active": true,
      "position": "string",
      "role": {
        "description": "string",
        "displayName": "Ava Chen",
        "name": "Ava Chen",
        "roleType": "string",
        "uuid": "string"
      },
      "status": "string",
      "user": {
        "email": "ava@example.com",
        "firstName": "Ava",
        "isActive": true,
        "jobFunction": "string",
        "lastName": "Chen",
        "position": "string"
      },
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `active` | boolean |  |
| `position` | string |  |
| `role.description` | string |  |
| `role.displayName` | string |  |
| `role.name` | string |  |
| `role.roleType` | string |  |
| `role.uuid` | string |  |
| `status` | string |  |
| `user.email` | string |  |
| `user.firstName` | string |  |
| `user.isActive` | boolean |  |
| `user.jobFunction` | string |  |
| `user.lastName` | string |  |
| `user.position` | string |  |
| `uuid` | string |  |

## Native endpoint

Through the native Avoma API, this operation is `GET /v1/users/` (base URL `https://api.avoma.com`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

