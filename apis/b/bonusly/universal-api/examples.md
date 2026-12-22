# Bonusly Universal API Examples

These examples use the MindCloud API key and Bonusly connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Me

Retrieves the authenticated user from Bonusly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/me/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/me/run', {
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
      "createdAt": "string",
      "displayName": "Ava Chen",
      "earningBalance": 1,
      "email": "ava@example.com",
      "givingBalance": 1,
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Me action reference](actions/me.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bonusly/latest/actions/me).

## Admin Create User

Creates a new user in Bonusly.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/admin-create-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com",
    "firstName": "Ava",
    "lastName": "Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bonusly/actions/admin-create-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com",
      "firstName": "Ava",
      "lastName": "Chen"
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
      "createdAt": "string",
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "id": "string",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Admin Create User action reference](actions/admin-create-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bonusly/latest/actions/admin-create-user).
