# Dungeon Fighter Online Universal API Examples

These examples use the MindCloud API key and Dungeon Fighter Online connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Servers

Retrieves server information from Dungeon Fighter Online.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/list-servers/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/dungeonFighterOnline/actions/list-servers/run', {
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
      "serverId": "string",
      "serverName": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Servers action reference](actions/list-servers.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/dungeonFighterOnline/latest/actions/list-servers).
