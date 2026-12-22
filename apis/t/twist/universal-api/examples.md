# Twist Universal API Examples

These examples use the MindCloud API key and Twist connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Current User

Retrieves the current authenticated user from Twist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/get-current-user/run', {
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
      "avatarUrls": {
        "s195": "https://example.com",
        "s35": "https://example.com",
        "s60": "https://example.com",
        "s640": "https://example.com"
      },
      "bot": true,
      "clientId": "string",
      "dateFormat": "string",
      "defaultWorkspace": 1,
      "email": "ava@example.com",
      "emails": [
        {
          "email": "ava@example.com",
          "primary": true
        }
      ],
      "featureIdentifier": "string",
      "firstName": "Ava",
      "id": 1,
      "lang": "string",
      "name": "Ava Chen",
      "removed": true,
      "restricted": true,
      "scheduledBanners": [
        "string"
      ],
      "setupPending": true,
      "shortName": "Ava Chen",
      "snoozed": true,
      "theme": "string",
      "timeFormat": "string",
      "timezone": "string",
      "version": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Current User action reference](actions/get-current-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/twist/latest/actions/get-current-user).

## Archive Channel

Archives an existing channel in Twist.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/twist/actions/archive-channel/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "channelId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/twist/actions/archive-channel/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "channelId": 1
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
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Archive Channel action reference](actions/archive-channel.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/twist/latest/actions/archive-channel).
