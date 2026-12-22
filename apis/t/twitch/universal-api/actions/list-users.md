# Twitch: List Users

Retrieves user profiles and metadata from Twitch.

```
POST https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-users/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Twitch `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twitch/actions/list-users/run', {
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
| `id` | string | no | Twitch user ID to look up. |
| `login` | string | no | Twitch login name to look up. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "broadcasterType": "string",
      "createdAt": "string",
      "description": "string",
      "displayName": "Ava Chen",
      "id": "string",
      "login": "string",
      "offlineImageUrl": "https://example.com",
      "profileImageUrl": "https://example.com",
      "type": "string",
      "viewCount": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `broadcasterType` | string |  |
| `createdAt` | string |  |
| `description` | string |  |
| `displayName` | string |  |
| `id` | string |  |
| `login` | string |  |
| `offlineImageUrl` | string |  |
| `profileImageUrl` | string |  |
| `type` | string |  |
| `viewCount` | number |  |

## Native endpoint

Through the native Twitch API, this operation is `GET /users` (base URL `https://api.twitch.tv/helix`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-users.md) for the provider-specific parameters and requirements.

