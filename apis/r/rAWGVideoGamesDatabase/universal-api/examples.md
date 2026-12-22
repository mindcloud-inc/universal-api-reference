# RAWG Video Games Database Universal API Examples

These examples use the MindCloud API key and RAWG Video Games Database connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Games

Retrieves games from RAWG Video Games Database.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rAWGVideoGamesDatabase/actions/list-games/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rAWGVideoGamesDatabase/actions/list-games/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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

See the full [List Games action reference](actions/list-games.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rAWGVideoGamesDatabase/latest/actions/list-games).
