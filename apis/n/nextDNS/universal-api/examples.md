# NextDNS Universal API Examples

These examples use the MindCloud API key and NextDNS connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves a configuration profile from NextDNS.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/get-profile/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string"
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
      "allowlist": [
        {}
      ],
      "denylist": [
        {}
      ],
      "fingerprint": "string",
      "id": "string",
      "name": "Ava Chen",
      "parentalControl": {},
      "privacy": {},
      "rewrites": [
        {}
      ],
      "security": {},
      "settings": {},
      "setup": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nextDNS/latest/actions/get-profile).

## Add Allowlist Domain

Creates an allowlist domain entry in a NextDNS profile.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/add-allowlist-domain/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "profileId": "string",
    "id": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/nextDNS/actions/add-allowlist-domain/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "profileId": "string",
      "id": "string"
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

See the full [Add Allowlist Domain action reference](actions/add-allowlist-domain.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/nextDNS/latest/actions/add-allowlist-domain).
