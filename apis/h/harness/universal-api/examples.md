# Harness Universal API Examples

These examples use the MindCloud API key and Harness connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User Info

Retrieves the current user from Harness.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-current-user-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/get-current-user-info/run', {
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
      "admin": true,
      "email": "ava@example.com",
      "name": "Ava Chen",
      "username": "Ava Chen",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User Info action reference](actions/get-current-user-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/harness/latest/actions/get-current-user-info).

## Create Connector

Creates a new connector in Harness.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/harness/actions/create-connector/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connector.identifier": "string",
    "connector.name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/harness/actions/create-connector/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connector.identifier": "string",
      "connector.name": "Ava Chen"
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
      "connector": {},
      "createdAt": 1,
      "lastModifiedAt": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Connector action reference](actions/create-connector.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/harness/latest/actions/create-connector).
