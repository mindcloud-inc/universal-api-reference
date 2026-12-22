# Resource Guru: Get Current User

Retrieves the current user from Resource Guru.

```
POST https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Resource Guru `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/resourceGuru/actions/get-current-user/run', {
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
      "activation_state": "string",
      "booking_rights": "string",
      "client_rights": "string",
      "created_at": "string",
      "downtime_rights": "string",
      "email": "ava@example.com",
      "first_name": "Ava",
      "id": 1,
      "image": "string",
      "images": {},
      "last_activity_at": "string",
      "last_login_at": "string",
      "last_logout_at": "string",
      "last_name": "Chen",
      "last_product_update_read_at": "string",
      "notices": {},
      "owner": true,
      "permissions": "string",
      "project_rights": "string",
      "report_rights": "string",
      "resource_rights": "string",
      "timesheet_rights": "string",
      "timezone": "string",
      "updated_at": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `activation_state` | string |  |
| `booking_rights` | string |  |
| `client_rights` | string |  |
| `created_at` | string |  |
| `downtime_rights` | string |  |
| `email` | string |  |
| `first_name` | string |  |
| `id` | number |  |
| `image` | string |  |
| `images` | object |  |
| `last_activity_at` | string |  |
| `last_login_at` | string |  |
| `last_logout_at` | string |  |
| `last_name` | string |  |
| `last_product_update_read_at` | string |  |
| `notices` | object |  |
| `owner` | boolean |  |
| `permissions` | string |  |
| `project_rights` | string |  |
| `report_rights` | string |  |
| `resource_rights` | string |  |
| `timesheet_rights` | string |  |
| `timezone` | string |  |
| `updated_at` | string |  |

## Native endpoint

Through the native Resource Guru API, this operation is `GET /users/me` (base URL `https://api.resourceguruapp.com/v1/{{credentials.accountId}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

