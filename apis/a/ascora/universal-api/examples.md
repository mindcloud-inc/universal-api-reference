# Ascora Universal API Examples

These examples use the MindCloud API key and Ascora connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Labour Roles

Retrieves available labour roles from Ascora.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-labour-roles/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/list-labour-roles/run', {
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

See the full [List Labour Roles action reference](actions/list-labour-roles.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ascora/latest/actions/list-labour-roles).

## Add Kits To Quote

Adds kits to a quote in Ascora.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/ascora/actions/add-kits-to-quote/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/ascora/actions/add-kits-to-quote/run', {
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

See the full [Add Kits To Quote action reference](actions/add-kits-to-quote.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/ascora/latest/actions/add-kits-to-quote).
