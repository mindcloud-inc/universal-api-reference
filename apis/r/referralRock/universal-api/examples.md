# Referral Rock Universal API Examples

These examples use the MindCloud API key and Referral Rock connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Programs

Retrieves referral programs from Referral Rock.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-programs/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {},
  "limit": 25,
  "offset": 0
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/list-programs/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {},
    limit: 25,
    offset: 0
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
      "directUrl": "https://example.com",
      "id": "string",
      "isActive": true,
      "memberOffer": "string",
      "name": "Ava Chen",
      "referralOffer": "string",
      "title": "string",
      "type": "string",
      "widgetUrl": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [List Programs action reference](actions/list-programs.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/referralRock/latest/actions/list-programs).

## Create Hook

Creates a webhook subscription in Referral Rock.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/create-hook/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "targetUrl": "https://example.com",
    "event": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/referralRock/actions/create-hook/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "targetUrl": "https://example.com",
      "event": "string"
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
      "web_hook_id": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Hook action reference](actions/create-hook.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/referralRock/latest/actions/create-hook).
