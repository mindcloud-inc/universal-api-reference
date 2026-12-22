# Mews Universal API Examples

These examples use the MindCloud API key and Mews connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Configuration

Retrieves enterprise configuration from Mews.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/get-configuration/run', {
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
      "enterprise": {},
      "isIdentityDocumentNumberRequired": true,
      "nowUtc": "2026-05-07T12:00:00.000Z",
      "paymentCardStorage": {},
      "service": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Configuration action reference](actions/get-configuration.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mews/latest/actions/get-configuration).

## Add Task

Creates a new task in Mews.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/mews/actions/add-task/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen",
    "deadlineUtc": "2026-05-07T12:00:00.000Z"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/mews/actions/add-task/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen",
      "deadlineUtc": "2026-05-07T12:00:00.000Z"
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
      "response": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add Task action reference](actions/add-task.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/mews/latest/actions/add-task).
