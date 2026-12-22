# HelloLeads Universal API Examples

These examples use the MindCloud API key and HelloLeads connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Lead Lists



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/list-lead-lists/run', {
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
      "created": "string",
      "list_key": "string",
      "modified": "string",
      "name": "Ava Chen",
      "owner": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Lead Lists action reference](actions/list-lead-lists.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/helloLeads/latest/actions/list-lead-lists).

## Create Lead



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/create-lead/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "first_name": "Ava",
    "list_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helloLeads/actions/create-lead/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "first_name": "Ava",
      "list_key": "string"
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
      "info": {},
      "lead_id": 1,
      "message": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Lead action reference](actions/create-lead.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/helloLeads/latest/actions/create-lead).
