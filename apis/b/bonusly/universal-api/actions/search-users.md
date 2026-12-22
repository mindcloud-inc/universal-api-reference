# Bonusly: Search Users

Finds users in Bonusly by search term.

```
POST https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/search-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bonusly `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/search-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/search-users/run', {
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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `search` | string | no | Search text for user autocomplete. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "canReceive": true,
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "fullPicUrl": "https://example.com",
      "id": "string",
      "profilePicUrl": "https://example.com",
      "userMode": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `canReceive` | boolean |  |
| `displayName` | string |  |
| `email` | string |  |
| `fullPicUrl` | string |  |
| `id` | string |  |
| `profilePicUrl` | string |  |
| `userMode` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Bonusly API, this operation is `GET /users/autocomplete` (base URL `https://bonus.ly/api/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-users.md) for the provider-specific parameters and requirements.

