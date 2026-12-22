# Discord: List Current User Guilds

Lists the current user's guilds in Discord.

```
POST https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-current-user-guilds/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord `connectionId` in the JSON body ([setup](../authentication.md)).

This action also supports [pagination](../pagination.md) (`limit`, `offset`).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-current-user-guilds/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-current-user-guilds/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `limit` | number | no | Maximum number of guilds to return (1-200). Example: `50`. |
| `withCounts` | boolean | no | Include approximate member and presence counts. Example: `false`. |

### Advanced

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `before` | string | no | Get guilds before this guild ID. Example: `123456789012345678`. |
| `after` | string | no | Get guilds after this guild ID. Example: `123456789012345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "banner": "string",
      "features": [
        "string"
      ],
      "icon": "string",
      "id": "string",
      "name": "Ava Chen",
      "owner": true,
      "permissions": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `banner` | string |  |
| `features` | array<string> |  |
| `icon` | string |  |
| `id` | string |  |
| `name` | string |  |
| `owner` | boolean |  |
| `permissions` | string |  |

## Native endpoint

Through the native Discord API, this operation is `GET /users/@me/guilds` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication and pagination. See the [native action reference](../../native-api/actions/list-current-user-guilds.md) for the provider-specific parameters and requirements.

