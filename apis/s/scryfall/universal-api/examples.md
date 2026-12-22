# Scryfall Universal API Examples

These examples use the MindCloud API key and Scryfall connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Sets

Retrieves all card sets from Scryfall.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/list-sets/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scryfall/actions/list-sets/run', {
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
      "card_count": 1,
      "code": "string",
      "digital": true,
      "foil_only": true,
      "id": "string",
      "name": "Ava Chen",
      "nonfoil_only": true,
      "released_at": "2026-05-07T12:00:00.000Z",
      "scryfall_uri": "string",
      "set_type": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Sets action reference](actions/list-sets.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scryfall/latest/actions/list-sets).
