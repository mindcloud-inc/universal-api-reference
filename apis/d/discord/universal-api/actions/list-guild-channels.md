# Discord: List Guild Channels

Lists channels in a Discord guild.

```
POST https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-guild-channels/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-guild-channels/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guildId": "123456789012345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discord/actions/list-guild-channels/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guildId": "123456789012345678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `guildId` | string | yes | Guild identifier. Example: `123456789012345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "bitrate": 1,
      "flags": 1,
      "guildId": "string",
      "iconEmoji": {
        "name": "Ava Chen"
      },
      "id": "string",
      "lastMessageId": "string",
      "name": "Ava Chen",
      "nsfw": true,
      "parentId": "string",
      "permissionOverwrites": [
        {}
      ],
      "position": 1,
      "rateLimitPerUser": 1,
      "type": 1,
      "userLimit": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bitrate` | number |  |
| `flags` | number |  |
| `guildId` | string |  |
| `iconEmoji` | object |  |
| `iconEmoji.name` | string |  |
| `id` | string |  |
| `lastMessageId` | string |  |
| `name` | string |  |
| `nsfw` | boolean |  |
| `parentId` | string |  |
| `permissionOverwrites` | array<object> |  |
| `position` | number |  |
| `rateLimitPerUser` | number |  |
| `type` | number |  |
| `userLimit` | number |  |

## Native endpoint

Through the native Discord API, this operation is `GET /guilds/:guildId/channels` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-guild-channels.md) for the provider-specific parameters and requirements.

