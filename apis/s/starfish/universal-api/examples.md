# Starfish Universal API Examples

These examples use the MindCloud API key and Starfish connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User

Retrieves the current authenticated user from Starfish.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starfish/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starfish/actions/get-current-user/run', {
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
      "displayName": "Ava Chen",
      "email": "ava@example.com",
      "id": 1,
      "meta": {},
      "rights": [
        "string"
      ],
      "status": 1,
      "type": "string",
      "userRegistered": "2026-05-07T12:00:00.000Z",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/starfish/latest/actions/get-current-user).

## Create Accommodation

Creates a new accommodation in Starfish.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/starfish/actions/create-accommodation/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/starfish/actions/create-accommodation/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "accommodationId": 1,
      "accommodationUid": "string",
      "adminId": 1,
      "arrangements": [
        {}
      ],
      "description": "string",
      "id": 1,
      "labels": [
        {}
      ],
      "media": [
        {}
      ],
      "meta": {},
      "name": "Ava Chen",
      "rank": 1,
      "services": [
        {}
      ],
      "status": "string",
      "translations": [
        {}
      ],
      "type": "string",
      "vatProcent": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Accommodation action reference](actions/create-accommodation.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/starfish/latest/actions/create-accommodation).
