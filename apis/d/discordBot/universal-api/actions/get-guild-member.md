# Discord-Bot: Get Guild Member

Retrieves a member from a Discord guild.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild-member/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild-member/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guildId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild-member/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guildId": "string",
      "userId": "string"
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
| `userId` | string | yes | Discord user ID. |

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

Through the native Discord-Bot API, this operation is `GET /guilds/:guildId/members/:userId` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-guild-member.md) for the provider-specific parameters and requirements.

