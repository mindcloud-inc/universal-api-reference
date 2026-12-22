# Discord-Bot: Get Reactions

Retrieves users who reacted to a Discord message.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-reactions/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-reactions/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "messageId": "string",
    "emojiName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-reactions/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "messageId": "string",
      "emojiName": "Ava Chen"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `after` | string | no | Return users after this user ID. |
| `channelId` | string | yes | Discord channel ID. |
| `messageId` | string | yes | Discord message ID. |
| `emojiName` | string | yes | URL-encoded emoji identifier. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "avatar": "string",
      "bot": true,
      "global_name": "Ava Chen",
      "id": "string",
      "username": "Ava Chen"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `avatar` | string |  |
| `bot` | boolean |  |
| `global_name` | string |  |
| `id` | string |  |
| `username` | string |  |

## Native endpoint

Through the native Discord-Bot API, this operation is `GET /channels/:channelId/messages/:messageId/reactions/:emojiName` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-reactions.md) for the provider-specific parameters and requirements.

