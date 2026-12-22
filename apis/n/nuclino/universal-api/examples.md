# Nuclino Universal API Examples

These examples use the MindCloud API key and Nuclino connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List teams

Retrieves a list of teams from Nuclino.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nuclino/actions/list-teams/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nuclino/actions/list-teams/run', {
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

See the full [List teams action reference](actions/list-teams.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nuclino/latest/actions/list-teams).

## Create item or collection

Creates a new item or collection in Nuclino.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nuclino/actions/create-item-or-collection/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nuclino/actions/create-item-or-collection/run', {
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

See the full [Create item or collection action reference](actions/create-item-or-collection.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nuclino/latest/actions/create-item-or-collection).
