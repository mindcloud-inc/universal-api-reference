# Scoreboard Buzz Universal API Examples

These examples use the MindCloud API key and Scoreboard Buzz connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Users

Retrieves users from Scoreboard Buzz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-users/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/list-users/run', {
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
      "id": 1,
      "user_email": "ava@example.com",
      "user_name": "Ava Chen"
    }
  ],
  "meta": {}
}
```

See the full [List Users action reference](actions/list-users.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scoreboardBuzz/latest/actions/list-users).

## Create Webhook Subscription

Creates a webhook subscription in Scoreboard Buzz.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/create-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetUrl": "https://example.com"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/scoreboardBuzz/actions/create-webhook-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetUrl": "https://example.com"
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
      "account_id": 1,
      "created": "2026-05-07T12:00:00.000Z",
      "event_type": "string",
      "id": 1,
      "status": 1,
      "target_url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Webhook Subscription action reference](actions/create-webhook-subscription.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/scoreboardBuzz/latest/actions/create-webhook-subscription).
