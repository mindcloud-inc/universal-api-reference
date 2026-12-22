# Vtiger CRM: Get Current User

Retrieves the current user profile from Vtiger CRM.

```
POST https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Vtiger CRM `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vtigerCRM/actions/get-current-user/run', {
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
      "email1": "ava@example.com",
      "first_name": "Ava",
      "id": "string",
      "is_admin": "string",
      "last_name": "Chen",
      "user_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `email1` | string | Primary email address. |
| `first_name` | string | User first name. |
| `id` | string | Vtiger user id. |
| `is_admin` | string | Whether the user is an administrator. |
| `last_name` | string | User last name. |
| `user_name` | string | Vtiger username. |

## Native endpoint

Through the native Vtiger CRM API, this operation is `GET /me` (base URL `{{credentials.apiBaseUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

