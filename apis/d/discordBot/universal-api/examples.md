# Discord-Bot Universal API Examples

These examples use the MindCloud API key and Discord-Bot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Bot User

Retrieves the current bot user from Discord.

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

Example response:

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

See the full [Get Current Bot User action reference](actions/get-current-bot-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/discordBot/latest/actions/get-current-bot-user).

## Add Guild Member Role

Adds a role to a Discord guild member.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/add-guild-member-role/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "guildId": "string",
    "userId": "string",
    "roleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/discordBot/actions/add-guild-member-role/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "guildId": "string",
      "userId": "string",
      "roleId": "string"
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Guild Member Role action reference](actions/add-guild-member-role.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/discordBot/latest/actions/add-guild-member-role).
