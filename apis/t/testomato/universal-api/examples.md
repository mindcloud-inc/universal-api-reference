# Testomato Universal API Examples

These examples use the MindCloud API key and Testomato connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Verify API token

Verifies an API token in Testomato.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/verify-api-token/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/verify-api-token/run', {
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
      "email": "ava@example.com",
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Verify API token action reference](actions/verify-api-token.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/testomato/latest/actions/verify-api-token).

## Add user to project

Adds a user to a Testomato project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/testomato/actions/add-user-to-project/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "email": "ava@example.com",
    "role": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/testomato/actions/add-user-to-project/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "email": "ava@example.com",
      "role": 1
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
      "canBeRemoved": true,
      "confirmed": true,
      "email": "ava@example.com",
      "id": 1,
      "isPayer": true,
      "notificationDelay": 1,
      "reportPeriod": "string",
      "role": {},
      "timezone": "string"
    }
  ],
  "meta": {}
}
```

See the full [Add user to project action reference](actions/add-user-to-project.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/testomato/latest/actions/add-user-to-project).
