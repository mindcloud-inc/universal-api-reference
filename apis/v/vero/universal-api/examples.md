# Vero Universal API Examples

These examples use the MindCloud API key and Vero connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Trigger

Retrieves a trigger record from Vero.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vero/actions/get-trigger/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "trigger_example"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vero/actions/get-trigger/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "trigger_example"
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
      "id": "string",
      "object": "string",
      "type": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Trigger action reference](actions/get-trigger.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vero/latest/actions/get-trigger).

## Alias

Aliases an existing user record in Vero.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vero/actions/alias/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "new_id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vero/actions/alias/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "new_id": "string"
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
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Alias action reference](actions/alias.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vero/latest/actions/alias).
