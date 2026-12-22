# Discord-Bot: Get Current Bot User

Retrieves the current bot user from Discord.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-current-bot-user/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-current-bot-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-current-bot-user/run', {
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
      "bot": true,
      "global_name": "Ava Chen",
      "id": "string",
      "locale": "string",
      "username": "Ava Chen",
      "verified": true
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `bot` | boolean |  |
| `global_name` | string |  |
| `id` | string |  |
| `locale` | string |  |
| `username` | string |  |
| `verified` | boolean |  |

## Native endpoint

Through the native Discord-Bot API, this operation is `GET /users/@me` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-current-bot-user.md) for the provider-specific parameters and requirements.

