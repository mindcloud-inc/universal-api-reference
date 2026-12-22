# XenForo: Get User

Retrieves the specified user from XenForo.

```
POST https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a XenForo `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xenForo/actions/get-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "123"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `id` | number | yes | ID of the user to retrieve. Example: `123`. |
| `withPosts` | boolean | no | If true, include a page of profile posts with the user response. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "pagination": {
        "current_page": 1,
        "total": 1
      },
      "profile_posts": [
        {}
      ],
      "user": {
        "email": "ava@example.com",
        "is_admin": true,
        "is_staff": true,
        "last_activity": 1,
        "register_date": 1,
        "user_id": 1,
        "username": "Ava Chen",
        "view_url": "https://example.com"
      }
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `pagination.current_page` | number |  |
| `pagination.total` | number |  |
| `profile_posts` | array<object> |  |
| `user.email` | string |  |
| `user.is_admin` | boolean |  |
| `user.is_staff` | boolean |  |
| `user.last_activity` | number |  |
| `user.register_date` | number |  |
| `user.user_id` | number |  |
| `user.username` | string |  |
| `user.view_url` | string |  |

## Native endpoint

Through the native XenForo API, this operation is `GET /users/:id/` (base URL `{{credentials.baseUrl}}/2310/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user.md) for the provider-specific parameters and requirements.

