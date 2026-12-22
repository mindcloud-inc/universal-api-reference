# Billit Universal API Examples

These examples use the MindCloud API key and Billit connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Information

Retrieves account information for the authenticated Billit user.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billit/actions/get-account-information/run', {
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
      "Companies": [
        {}
      ],
      "Email": "ava@example.com",
      "LoginOrRegisterNeeded": true,
      "UserCompanyRoles": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get Account Information action reference](actions/get-account-information.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/billit/latest/actions/get-account-information).

## Create Party

Creates a new party in Billit.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/billit/actions/create-party/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "Name": "Ava Chen",
    "PartyType": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/billit/actions/create-party/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "Name": "Ava Chen",
      "PartyType": "string"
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
      "data": 1
    }
  ],
  "meta": {}
}
```

See the full [Create Party action reference](actions/create-party.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/billit/latest/actions/create-party).
