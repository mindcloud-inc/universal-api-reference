# TRIGGERcmd Universal API Examples

These examples use the MindCloud API key and TRIGGERcmd connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Commands

Retrieves a list of commands from TRIGGERcmd.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tRIGGERcmd/actions/list-commands/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tRIGGERcmd/actions/list-commands/run', {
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

See the full [List Commands action reference](actions/list-commands.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tRIGGERcmd/latest/actions/list-commands).

## Trigger Command

Triggers a command on a computer in TRIGGERcmd.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tRIGGERcmd/actions/trigger-command/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "computer": "string",
    "trigger": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tRIGGERcmd/actions/trigger-command/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "computer": "string",
      "trigger": "string"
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

See the full [Trigger Command action reference](actions/trigger-command.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/tRIGGERcmd/latest/actions/trigger-command).
