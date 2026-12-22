# Landbot Universal API Examples

These examples use the MindCloud API key and Landbot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Channel

Retrieves a channel from Landbot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-channel/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/get-channel/run', {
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
      "active": true,
      "chats": 1,
      "createdAt": 1,
      "hooks": [
        "string"
      ],
      "hsm": 1,
      "id": 1,
      "name": "Ava Chen",
      "token": "string",
      "type": "string",
      "uuid": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Channel action reference](actions/get-channel.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/landbot/latest/actions/get-channel).

## Archive Customer

Archives a customer in Landbot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/landbot/actions/archive-customer/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "customerId": 1
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/landbot/actions/archive-customer/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "customerId": 1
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
      "success": true
    }
  ],
  "meta": {}
}
```

See the full [Archive Customer action reference](actions/archive-customer.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/landbot/latest/actions/archive-customer).
