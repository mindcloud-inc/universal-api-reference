# Discord-Bot: Get Guild

Retrieves a Discord guild by ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Discord-Bot `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guildId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/get-guild/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guildId": "string"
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

## Response

```json
{
  "success": true,
  "data": [
    {
      "features": [
        "string"
      ],
      "id": "string",
      "name": "Ava Chen",
      "owner_id": "string",
      "preferred_locale": "string",
      "roles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `features` | array<string> |  |
| `id` | string |  |
| `name` | string |  |
| `owner_id` | string |  |
| `preferred_locale` | string |  |
| `roles` | array<object> |  |

## Native endpoint

Through the native Discord-Bot API, this operation is `GET /guilds/:guildId` (base URL `https://discord.com/api/v10`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-guild.md) for the provider-specific parameters and requirements.

