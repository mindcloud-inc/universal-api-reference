# BuildChatbot Universal API Examples

These examples use the MindCloud API key and BuildChatbot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Tenant Bots

Retrieves tenant bot records from BuildChatbot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/list-tenant-bots/run', {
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
      "data": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List Tenant Bots action reference](actions/list-tenant-bots.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/buildChatbot/latest/actions/list-tenant-bots).

## Create User Via Form

Creates a user in BuildChatbot via form signup.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/create-user-via-form/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/buildChatbot/actions/create-user-via-form/run', {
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
      "data": {},
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create User Via Form action reference](actions/create-user-via-form.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/buildChatbot/latest/actions/create-user-via-form).
