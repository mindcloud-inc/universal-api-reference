# Discord-Bot: Create Message

Creates a message in a Discord channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/create-message/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/create-message/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "content": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/create-message/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "content": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `channelId` | string | yes | Discord channel ID. |
| `content` | string | yes | Message contents, up to 2000 characters. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "attachments": [
        {}
      ],
      "author": {},
      "channel_id": "string",
      "content": "string",
      "edited_timestamp": "2026-05-07T12:00:00.000Z",
      "embeds": [
        {}
      ],
      "id": "string",
      "pinned": true,
      "timestamp": "2026-05-07T12:00:00.000Z",
      "type": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `attachments` | array<object> |  |
| `author` | object |  |
| `channel_id` | string |  |
| `content` | string |  |
| `edited_timestamp` | date |  |
| `embeds` | array<object> |  |
| `id` | string |  |
| `pinned` | boolean |  |
| `timestamp` | date |  |
| `type` | number |  |

## Native endpoint

Through the native Discord-Bot API, this operation is `POST /channels/:channelId/messages` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/create-message.md) for the provider-specific parameters and requirements.

