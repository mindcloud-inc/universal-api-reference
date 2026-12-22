# Pushbullet Universal API Examples

These examples use the MindCloud API key and Pushbullet connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User

Retrieves the current user from Pushbullet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/get-current-user/run', {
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
      "active": true,
      "created": 1,
      "email": "ava@example.com",
      "emailNormalized": "ava@example.com",
      "iden": "string",
      "imageUrl": "https://example.com",
      "maxUploadSize": 1,
      "modified": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pushBullet/latest/actions/get-current-user).

## Create Chat

Creates a new chat in Pushbullet.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/create-chat/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pushBullet/actions/create-chat/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "email": "ava@example.com"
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
      "active": true,
      "created": 1,
      "email": "ava@example.com",
      "iden": "string",
      "modified": 1,
      "name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [Create Chat action reference](actions/create-chat.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pushBullet/latest/actions/create-chat).
