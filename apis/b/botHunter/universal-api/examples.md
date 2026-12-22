# BotHunter Universal API Examples

These examples use the MindCloud API key and BotHunter connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Community Variable

Retrieves a BotHunter community variable value.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/get-community-variable/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "varId": "607d97c6a01c6a25972ed95e"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/get-community-variable/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "varId": "607d97c6a01c6a25972ed95e"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [
    {
      "value": "string",
      "varId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Community Variable action reference](actions/get-community-variable.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/botHunter/latest/actions/get-community-variable).

## Add User To Bot

Creates a BotHunter bot enrollment for a user in a specified channel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/add-user-to-bot/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/botHunter/actions/add-user-to-bot/run', {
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

Example response:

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

See the full [Add User To Bot action reference](actions/add-user-to-bot.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/botHunter/latest/actions/add-user-to-bot).
