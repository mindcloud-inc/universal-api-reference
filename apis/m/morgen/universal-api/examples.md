# Morgen Universal API Examples

These examples use the MindCloud API key and Morgen connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Integration Accounts

Retrieves connected integration accounts from Morgen.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morgen/actions/list-integration-accounts/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morgen/actions/list-integration-accounts/run', {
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

See the full [List Integration Accounts action reference](actions/list-integration-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/morgen/latest/actions/list-integration-accounts).

## Close Task

Marks a task as completed in Morgen.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/morgen/actions/close-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/morgen/actions/close-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string"
    }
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

See the full [Close Task action reference](actions/close-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/morgen/latest/actions/close-task).
