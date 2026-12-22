# Appwrite Universal API Examples

These examples use the MindCloud API key and Appwrite connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List users

Retrieves a list of users from your Appwrite project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-list/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/users-list/run', {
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
      "total": 1,
      "users": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [List users action reference](actions/users-list.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appwrite/latest/actions/users-list).

## Create account

Creates a new account in your Appwrite project.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/account-create/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": "string",
    "email": "ava@example.com",
    "password": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/appwrite/actions/account-create/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": "string",
      "email": "ava@example.com",
      "password": "string"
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
      "$createdAt": "string",
      "$id": "string",
      "$updatedAt": "string",
      "accessedAt": "string",
      "email": "ava@example.com",
      "emailVerification": true,
      "hash": "string",
      "hashOptions": {},
      "labels": [
        "string"
      ],
      "mfa": true,
      "name": "Ava Chen",
      "password": "string",
      "passwordUpdate": "string",
      "phone": "string",
      "phoneVerification": true,
      "prefs": {},
      "registration": "string",
      "status": true,
      "targets": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Create account action reference](actions/account-create.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/appwrite/latest/actions/account-create).
