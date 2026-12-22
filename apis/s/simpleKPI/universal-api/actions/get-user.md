# SimpleKPI: Get User

Retrieves a user record from SimpleKPI.

```
POST https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a SimpleKPI `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/simpleKPI/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": 1
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | SimpleKPI user ID. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "can_admin_settings": true,
      "can_manage_users": true,
      "created_at": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": 1,
      "last_login_at": "string",
      "last_name": "Chen",
      "last_password_changed_at": "string",
      "password": "string",
      "updated_at": "string",
      "user_status_id": "string",
      "user_type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `can_admin_settings` | boolean |  |
| `can_manage_users` | boolean |  |
| `created_at` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | number |  |
| `last_login_at` | string |  |
| `last_name` | string |  |
| `last_password_changed_at` | string |  |
| `password` | string |  |
| `updated_at` | string |  |
| `user_status_id` | string |  |
| `user_type` | string |  |

## Native endpoint

Through the native SimpleKPI API, this operation is `GET users/:id` (base URL `https://{{credentials.subdomain}}.simplekpi.com/api/`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

