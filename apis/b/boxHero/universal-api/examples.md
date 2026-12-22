# BoxHero Universal API Examples

These examples use the MindCloud API key and BoxHero connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Linked Team

Retrieves the linked team from BoxHero.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-linked-team/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/get-linked-team/run', {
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
      "currency_symbol": "string",
      "id": 1,
      "memo": "string",
      "mode": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Linked Team action reference](actions/get-linked-team.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/boxHero/latest/actions/get-linked-team).

## Create Item

Creates a new item in BoxHero.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/create-item/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/boxHero/actions/create-item/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "id": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Item action reference](actions/create-item.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/boxHero/latest/actions/create-item).
