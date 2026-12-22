# lobst.rs: Get User Profile

Retrieves a user profile from lobst.rs.

```
POST https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/get-user-profile/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a lobst.rs `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/get-user-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "jcs"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/lobstrs/actions/get-user-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "jcs"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `username` | string | yes | Lobsters username, such as jcs. Example: `jcs`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "about": "string",
      "avatar_url": "https://example.com",
      "created_at": "2026-05-07T12:00:00.000Z",
      "github_username": "Ava Chen",
      "invited_by_user": "string",
      "is_admin": true,
      "is_moderator": true,
      "karma": 1,
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `about` | string |  |
| `avatar_url` | string |  |
| `created_at` | date |  |
| `github_username` | string |  |
| `invited_by_user` | string |  |
| `is_admin` | boolean |  |
| `is_moderator` | boolean |  |
| `karma` | number |  |
| `username` | string |  |

## Native endpoint

Through the native lobst.rs API, this operation is `GET /~:username.json` (base URL `https://lobste.rs`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-user-profile.md) for the provider-specific parameters and requirements.

