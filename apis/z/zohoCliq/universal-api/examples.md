# Zoho Cliq Universal API Examples

These examples use the MindCloud API key and Zoho Cliq connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Current Status

Retrieves the current user status from Zoho Cliq.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-current-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/retrieve-current-status/run', {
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
      "data": {},
      "type": "string",
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Current Status action reference](actions/retrieve-current-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoCliq/latest/actions/retrieve-current-status).

## Add Channel Members

Adds members to a Zoho Cliq channel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/add-channel-members/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": "string",
    "userIds[]": [
      "string"
    ]
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zohoCliq/actions/add-channel-members/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": "string",
      "userIds[]": ["string"]
    }
  })
});

const { success, data } = await response.json();
```

Example response:

```json
{
  "success": true,
  "data": [],
  "meta": {}
}
```

See the full [Add Channel Members action reference](actions/add-channel-members.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/zohoCliq/latest/actions/add-channel-members).
