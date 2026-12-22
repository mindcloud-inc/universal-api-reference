# WebinarGeek Universal API Examples

These examples use the MindCloud API key and WebinarGeek connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Retrieve Account Metadata



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-account-metadata/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/retrieve-account-metadata/run', {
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
      "company": "string",
      "email": "ava@example.com"
    }
  ],
  "meta": {}
}
```

See the full [Retrieve Account Metadata action reference](actions/retrieve-account-metadata.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webinarGeek/latest/actions/retrieve-account-metadata).

## Subscribe to Broadcast



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/subscribe-to-broadcast/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "broadcastId": 1,
    "firstname": "Ava",
    "email": "ava@example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/webinarGeek/actions/subscribe-to-broadcast/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "broadcastId": 1,
      "firstname": "Ava",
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
      "confirmationLink": "https://example.com",
      "createdAt": 1,
      "eligibleToWatch": true,
      "email": "ava@example.com",
      "emailVerified": true,
      "firstname": "Ava",
      "id": 1,
      "unsubscribed": true,
      "watchLink": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Subscribe to Broadcast action reference](actions/subscribe-to-broadcast.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/webinarGeek/latest/actions/subscribe-to-broadcast).
