# Discord: Get Channel

Retrieves a Discord channel by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/discord/actions/get-channel/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discord/actions/get-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "123456789012345678"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discord/actions/get-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "123456789012345678"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Channel identifier. Example: `123456789012345678`. |

## Response

```json
{
  "success": true,
  "data": [
    {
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
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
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

## Native endpoint

Through the native Discord API, this operation is `GET /channels/:channelId` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-channel.md) for the provider-specific parameters and requirements.

