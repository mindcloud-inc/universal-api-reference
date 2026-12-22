# Pastefy: Get Current User



```
POST https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/get-current-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Pastefy `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pastefy/actions/get-current-user/run', {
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
      "auth_type": "string",
      "auth_types": [
        "string"
      ],
      "color": "string",
      "display_name": "Ava Chen",
      "id": "string",
      "logged_in": true,
      "name": "Ava Chen",
      "profile_picture": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `auth_type` | string | The primary auth type used by the user account. |
| `auth_types` | array<string> | The auth providers enabled for the user account. |
| `color` | string | The profile color value for the current user. |
| `display_name` | string | The display name shown for the current user. |
| `id` | string | The Pastefy user identifier. |
| `logged_in` | boolean | Whether the request is authenticated for the current Pastefy user. |
| `name` | string | The Pastefy username. |
| `profile_picture` | string | The profile picture URL for the current user. |
| `type` | string | The Pastefy account type. |

## Native endpoint

Through the native Pastefy API, this operation is `GET /user` (base URL `https://pastefy.app/api/v2`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-user.md) for the provider-specific parameters and requirements.

