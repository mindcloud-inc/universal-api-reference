# Onfleet Universal API Examples

These examples use the MindCloud API key and Onfleet connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Test API Key

Tests an Onfleet API key for validity.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/test-api-key/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/test-api-key/run', {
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
      "message": "string"
    }
  ],
  "meta": {}
}
```

See the full [Test API Key action reference](actions/test-api-key.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/onfleet/latest/actions/test-api-key).

## Auto-Assign Tasks

Assigns tasks to workers automatically in Onfleet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/auto-assign-tasks/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "tasks[]": [
      "string"
    ],
    "options.mode": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onfleet/actions/auto-assign-tasks/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "tasks[]": ["string"],
      "options.mode": "string"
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
      "assignedTasks": {},
      "assignedTasksCount": 1
    }
  ],
  "meta": {}
}
```

See the full [Auto-Assign Tasks action reference](actions/auto-assign-tasks.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/onfleet/latest/actions/auto-assign-tasks).
