# Discord-Bot: Search Guild Members

Finds Discord guild members by username or nickname prefix.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/search-guild-members/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/search-guild-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guildId": "string",
    "query": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/search-guild-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guildId": "string",
      "query": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guildId` | string | yes | Discord guild (server) ID. |
| `query` | string | yes | Username or nickname prefix to search for. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "deaf": true,
      "joined_at": "2026-05-07T12:00:00.000Z",
      "mute": true,
      "nick": "string",
      "pending": true,
      "roles": [
        "string"
      ],
      "user": {}
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deaf` | boolean |  |
| `joined_at` | date |  |
| `mute` | boolean |  |
| `nick` | string |  |
| `pending` | boolean |  |
| `roles` | array<string> |  |
| `user` | object |  |

## Native endpoint

Through the native Discord-Bot API, this operation is `GET /guilds/:guildId/members/search` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/search-guild-members.md) for the provider-specific parameters and requirements.

