# Bridgit Bench Universal API Examples

These examples use the MindCloud API key and Bridgit Bench connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## List Accounts



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-accounts/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/list-accounts/run', {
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
      "id": 1,
      "name": "Ava Chen",
      "logoUrl": "https://example.com",
      "status": "string",
      "numProjects": 1,
      "numPeople": 1,
      "numMembers": 1,
      "expiryDate": "string",
      "totalPeopleAttachmentBytes": 1,
      "useMetricUnits": true,
      "organizationId": "string",
      "isDemo": true,
      "companyType": "string",
      "marketSegment": "string"
    }
  ],
  "meta": {}
}
```

See the full [List Accounts action reference](actions/list-accounts.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bridgitBench/latest/actions/list-accounts).

## Create Account Certification



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/create-account-certification/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "accountId": 1,
    "name": "Ava Chen",
    "abbreviation": "string",
    "requireExpiration": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bridgitBench/actions/create-account-certification/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "accountId": 1,
      "name": "Ava Chen",
      "abbreviation": "string",
      "requireExpiration": true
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

See the full [Create Account Certification action reference](actions/create-account-certification.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/bridgitBench/latest/actions/create-account-certification).
