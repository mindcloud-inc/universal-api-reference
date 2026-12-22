# Rocketlane Universal API Examples

These examples use the MindCloud API key and Rocketlane connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Users

Lists users in Rocketlane.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketlane/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketlane/actions/list-users/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "capacityInMinutes": 1,
      "company": {},
      "createdAt": 1,
      "createdBy": {},
      "email": "ava@example.com",
      "fields": [
        {}
      ],
      "firstName": "Ava",
      "holidayCalendar": {},
      "lastName": "Chen",
      "permission": {},
      "profilePictureUrl": "https://example.com",
      "role": {},
      "status": "string",
      "type": "string",
      "updatedAt": 1,
      "updatedBy": {},
      "userId": 1
    }
  ],
  "meta": {}
}
```

See the full [List Users action reference](actions/list-users.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rocketlane/latest/actions/list-users).

## Add Conversation Members

Adds members to a conversation in Rocketlane.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/rocketlane/actions/add-conversation-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "conversationId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/rocketlane/actions/add-conversation-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "conversationId": 1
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
      "conversationId": 1,
      "members": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Add Conversation Members action reference](actions/add-conversation-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/rocketlane/latest/actions/add-conversation-members).
