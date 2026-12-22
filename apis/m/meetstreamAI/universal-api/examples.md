# Meetstream AI Universal API Examples

These examples use the MindCloud API key and Meetstream AI connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Bots

Retrieves bots from Meetstream AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/list-bots/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [List Bots action reference](actions/list-bots.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/meetstreamAI/latest/actions/list-bots).

## Create Bot

Creates a new bot in Meetstream AI.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/create-bot/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "meetingLink": "https://example.com",
    "botName": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/meetstreamAI/actions/create-bot/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "meetingLink": "https://example.com",
      "botName": "Ava Chen"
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
      "joinAt": "string",
      "meetingUrl": "https://example.com",
      "scheduleName": "Ava Chen",
      "status": "string",
      "transcriptId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Bot action reference](actions/create-bot.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/meetstreamAI/latest/actions/create-bot).
