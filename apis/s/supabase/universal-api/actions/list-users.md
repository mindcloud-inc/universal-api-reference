# Supabase: List Users

Retrieves users from Supabase Auth administration.

```
POST https://connect.mindcloud.co/v2/universal/apps/supabase/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Supabase `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/supabase/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/supabase/actions/list-users/run', {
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
      "aud": "string",
      "users": [
        {
          "createdAt": "2026-05-07T12:00:00.000Z",
          "email": "ava@example.com",
          "id": "string",
          "isAnonymous": true,
          "phone": "string",
          "role": "string",
          "updatedAt": "2026-05-07T12:00:00.000Z"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `aud` | string |  |
| `users` | array<object> |  |
| `users[].createdAt` | date |  |
| `users[].email` | string |  |
| `users[].id` | string |  |
| `users[].isAnonymous` | boolean |  |
| `users[].phone` | string |  |
| `users[].role` | string |  |
| `users[].updatedAt` | date |  |

## Native endpoint

Through the native Supabase API, this operation is `GET /auth/v1/admin/users` (base URL `{{credentials.projectUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

