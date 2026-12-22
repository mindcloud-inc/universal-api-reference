# ProvenExpert Universal API Examples

These examples use the MindCloud API key and ProvenExpert connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Profile

Retrieves your profile from ProvenExpert.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/get-profile/run', {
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
      "contact": {
        "country": "string",
        "email": "ava@example.com"
      },
      "created": 1,
      "customerId": 1,
      "email": "ava@example.com",
      "expirePlan": "string",
      "expiryDate": "2026-05-07T12:00:00.000Z",
      "plan": "string",
      "profileUrl": "https://example.com",
      "public": 1
    }
  ],
  "meta": {}
}
```

See the full [Get Profile action reference](actions/get-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/provenExpert/latest/actions/get-profile).

## Create Invitation Link

Creates a personal survey invitation link in ProvenExpert.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/create-invitation-link/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "data.code": "VRTQ13",
    "data.email": "reviewer@example.org"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/provenExpert/actions/create-invitation-link/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "data.code": "VRTQ13",
      "data.email": "reviewer@example.org"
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
      "exists": 1,
      "url": "https://example.com"
    }
  ],
  "meta": {}
}
```

See the full [Create Invitation Link action reference](actions/create-invitation-link.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/provenExpert/latest/actions/create-invitation-link).
