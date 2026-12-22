# Hyrule Compendium Universal API Examples

These examples use the MindCloud API key and Hyrule Compendium connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Entry



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/get-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "entry": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/hyruleCompendium/actions/get-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "entry": "string"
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
      "data": {
        "category": "string",
        "common_locations": [
          "string"
        ],
        "cooking_effect": "string",
        "description": "string",
        "dlc": true,
        "drops": [
          "string"
        ],
        "edible": true,
        "fuse_attack_power": 1,
        "hearts_recovered": 1,
        "id": 1,
        "image": "string",
        "name": "Ava Chen",
        "properties": {
          "attack": 1,
          "defense": 1,
          "effect": "string",
          "type": "string"
        }
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Entry action reference](actions/get-entry.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/hyruleCompendium/latest/actions/get-entry).
