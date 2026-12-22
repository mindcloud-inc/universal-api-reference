# BotHunter: Remove User From Bot

Deletes a BotHunter bot enrollment for a user in a specified channel.

```
POST https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/remove-user-from-bot/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a BotHunter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/remove-user-from-bot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "botId": "607d97c6a01c6a25972ed95e",
    "uid": "102036383",
    "channel": "VK"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/remove-user-from-bot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "botId": "607d97c6a01c6a25972ed95e",
      "uid": "102036383",
      "channel": "VK"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `botId` | string | yes | ID of the BotHunter bot to remove the user from. Example: `607d97c6a01c6a25972ed95e`. |
| `uid` | string | yes | User ID in the social network or messenger channel. Example: `102036383`. |
| `channel` | list<string> | yes | Channel identifier. Documented values: VK, TG, MAX, OK. One of: `MAX`, `OK`, `TG`, `VK`. Example: `VK`. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "botId": "string",
      "channel": "string",
      "message": "string",
      "success": true,
      "uid": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `botId` | string | Bot ID used in the request. |
| `channel` | string | Channel code used in the request. |
| `message` | string | Provider message, when returned. |
| `success` | boolean | Whether BotHunter accepted the remove-user request. |
| `uid` | string | Social or messenger user ID used in the request. |

## Native endpoint

Through the native BotHunter API, this operation is `POST /bots/removeUser` (base URL `https://smm.targethunter.ru/api`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/remove-user-from-bot.md) for the provider-specific parameters and requirements.

