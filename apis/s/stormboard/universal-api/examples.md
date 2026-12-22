# Stormboard Universal API Examples

These examples use the MindCloud API key and Stormboard connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Authentication

Checks whether your Stormboard authentication token is valid.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/check-authentication/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/check-authentication/run', {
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
      "message": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Check Authentication action reference](actions/check-authentication.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stormboard/latest/actions/check-authentication).

## Accept Storm Invite

Accepts a Storm invite in Stormboard.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/accept-storm-invite/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "stormId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/stormboard/actions/accept-storm-invite/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "stormId": 1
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
      "message": "string",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Accept Storm Invite action reference](actions/accept-storm-invite.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/stormboard/latest/actions/accept-storm-invite).
