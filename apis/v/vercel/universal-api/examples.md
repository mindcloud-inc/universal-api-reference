# Vercel Universal API Examples

These examples use the MindCloud API key and Vercel connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User

Retrieves the authenticated user from Vercel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/get-user/run', {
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
      "avatar": {},
      "billing": {
        "address": {},
        "cancelation": {},
        "currency": "string",
        "email": {},
        "language": {},
        "name": {},
        "period": {},
        "plan": "string",
        "platform": "string",
        "status": "string",
        "tax": {},
        "trial": {}
      },
      "createdAt": 1,
      "dataCache": {
        "excessBillingEnabled": true
      },
      "defaultTeamId": "string",
      "email": "ava@example.com",
      "hasTrialAvailable": true,
      "id": "string",
      "name": {},
      "remoteCaching": {
        "enabled": true
      },
      "resourceConfig": {
        "concurrentBuilds": 1
      },
      "softBlock": {},
      "stagingPrefix": "string",
      "username": "Ava Chen",
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get User action reference](actions/get-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vercel/latest/actions/get-user).

## Add Domain

Adds an existing domain to Vercel.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/vercel/actions/add-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "name": "Ava Chen"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/vercel/actions/add-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "name": "Ava Chen"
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
      "domain": {}
    }
  ],
  "meta": {}
}
```

See the full [Add Domain action reference](actions/add-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/vercel/latest/actions/add-domain).
