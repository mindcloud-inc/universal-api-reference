# PresEngage Universal API Examples

These examples use the MindCloud API key and PresEngage connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Authenticated User

Retrieves authenticated user details from PresEngage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presEngage/actions/get-authenticated-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presEngage/actions/get-authenticated-user/run', {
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
      "email": "ava@example.com",
      "fname": "Ava Chen",
      "lname": "Ava Chen",
      "status": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Authenticated User action reference](actions/get-authenticated-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/presEngage/latest/actions/get-authenticated-user).

## Create Webhook Subscription

Creates a new webhook subscription in PresEngage.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/presEngage/actions/create-webhook-subscription/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetUrl": "https://example.com/webhook"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/presEngage/actions/create-webhook-subscription/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetUrl": "https://example.com/webhook"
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

See the full [Create Webhook Subscription action reference](actions/create-webhook-subscription.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/presEngage/latest/actions/create-webhook-subscription).
