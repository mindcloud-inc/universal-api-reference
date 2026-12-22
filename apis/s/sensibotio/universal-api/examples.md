# Sensibot.io Universal API Examples

These examples use the MindCloud API key and Sensibot.io connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Assistant

Retrieves assistant details from Sensibot.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sensibotio/actions/get-assistant/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sensibotio/actions/get-assistant/run', {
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
      "data": [
        [
          {}
        ]
      ],
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Assistant action reference](actions/get-assistant.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sensibotio/latest/actions/get-assistant).

## Assistant Bot Type

Updates the assistant bot type in Sensibot.io.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/sensibotio/actions/assistant-bot-type/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/sensibotio/actions/assistant-bot-type/run', {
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
      "message": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Assistant Bot Type action reference](actions/assistant-bot-type.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/sensibotio/latest/actions/assistant-bot-type).
