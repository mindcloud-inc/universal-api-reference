# Uspacy Universal API Examples

These examples use the MindCloud API key and Uspacy connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Self Profile

Retrieves the authenticated user profile from Uspacy.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/get-self-profile/run', {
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
      "firstName": "Ava",
      "id": 1,
      "isOnline": true,
      "lastName": "Chen",
      "lastSeenAt": "2026-05-07T12:00:00.000Z",
      "registered": true
    }
  ],
  "meta": {}
}
```

See the full [Get Self Profile action reference](actions/get-self-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uspacy/latest/actions/get-self-profile).

## Create Activity

Creates a new activity in Uspacy.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/create-activity/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "title": "string",
    "start_time": 1,
    "end_time": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/uspacy/actions/create-activity/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "title": "string",
      "start_time": 1,
      "end_time": 1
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
      "created_at": 1,
      "end_time": 1,
      "id": 1,
      "priority": "string",
      "responsible_id": 1,
      "start_time": 1,
      "status": "string",
      "title": "string",
      "type": "string",
      "updated_at": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Activity action reference](actions/create-activity.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/uspacy/latest/actions/create-activity).
