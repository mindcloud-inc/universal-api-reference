# Pachca (Admin) Universal API Examples

These examples use the MindCloud API key and Pachca (Admin) connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves your profile from the Pachca Admin API.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/get-profile/run', {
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
      "data": {
        "bot": true,
        "createdAt": "string",
        "department": {},
        "email": "ava@example.com",
        "firstName": "Ava",
        "id": 1,
        "imageUrl": {},
        "inviteStatus": "string",
        "lastActivityAt": "string",
        "lastName": "Chen",
        "nickname": "Ava Chen",
        "phoneNumber": {},
        "role": "string",
        "sso": true,
        "suspended": true,
        "timeZone": "string",
        "title": {},
        "userStatus": {}
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pachcaAdmin/latest/actions/get-profile).

## Add Chat Group Tags



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/add-chat-group-tags/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "groupTagIds[]": [
      1
    ],
    "id": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pachcaAdmin/actions/add-chat-group-tags/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "groupTagIds[]": [1],
      "id": 1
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
      "data": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Chat Group Tags action reference](actions/add-chat-group-tags.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pachcaAdmin/latest/actions/add-chat-group-tags).
