# Xano Universal API Examples

These examples use the MindCloud API key and Xano connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User

Retrieves the authenticated user from Xano.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xano/actions/get-current-user/run', {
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
      "extras": {
        "instance": {
          "display": "string",
          "id": 1,
          "name": "Ava Chen"
        }
      },
      "id": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xano/latest/actions/get-current-user).

## Create API

Creates a new API endpoint in Xano.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/xano/actions/create-api/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "apigroup_id": 1,
    "description": "string",
    "name": "Ava Chen",
    "verb": "string",
    "workspace_id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/xano/actions/create-api/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "apigroup_id": 1,
      "description": "string",
      "name": "Ava Chen",
      "verb": "string",
      "workspace_id": 1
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
      "auth": true,
      "cache": {
        "active": true,
        "auth": true,
        "datasource": true,
        "input": true,
        "ip": true,
        "ttl": 1
      },
      "createdAt": "2026-05-07T12:00:00.000Z",
      "description": "string",
      "docs": "string",
      "guid": "string",
      "id": 1,
      "name": "Ava Chen",
      "updatedAt": "2026-05-07T12:00:00.000Z",
      "verb": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create API action reference](actions/create-api.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/xano/latest/actions/create-api).
