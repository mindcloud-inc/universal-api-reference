# NextLead Universal API Examples

These examples use the MindCloud API key and NextLead connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Identify Organization

Verifies your API key and retrieves your NextLead organization.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/identify-organization/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/identify-organization/run', {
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
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Identify Organization action reference](actions/identify-organization.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nextLead/latest/actions/identify-organization).

## Create Action

Creates a new task in NextLead.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/create-action/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "column": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextLead/actions/create-action/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "column": "string"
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
      "message": "string",
      "project": {}
    }
  ],
  "meta": {}
}
```

See the full [Create Action action reference](actions/create-action.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nextLead/latest/actions/create-action).
