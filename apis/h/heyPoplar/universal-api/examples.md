# HeyPoplar Universal API Examples

These examples use the MindCloud API key and HeyPoplar connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current Organization

Retrieves the current organization from HeyPoplar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-current-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/get-current-organization/run', {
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
      "id": "string",
      "mode": "string",
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Current Organization action reference](actions/get-current-organization.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/heyPoplar/latest/actions/get-current-organization).

## Add Do Not Mail Entry

Creates a do-not-mail entry in HeyPoplar.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/add-do-not-mail-entry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/heyPoplar/actions/add-do-not-mail-entry/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Add Do Not Mail Entry action reference](actions/add-do-not-mail-entry.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/heyPoplar/latest/actions/add-do-not-mail-entry).
