# Stream Universal API Examples

These examples use the MindCloud API key and Stream connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get App Settings

Retrieves app settings from Stream.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stream/actions/get-app-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stream/actions/get-app-settings/run', {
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
      "app": {},
      "duration": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get App Settings action reference](actions/get-app-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stream/latest/actions/get-app-settings).

## Ban User

Bans a user in Stream.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stream/actions/ban-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetUserId": "string",
    "userId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stream/actions/ban-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetUserId": "string",
      "userId": "string"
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
      "duration": "string"
    }
  ],
  "meta": {}
}
```

See the full [Ban User action reference](actions/ban-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stream/latest/actions/ban-user).
