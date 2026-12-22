# Onethread Universal API Examples

These examples use the MindCloud API key and Onethread connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get User Meta Data



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-user-meta-data/run', {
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
      "accounts": [
        {}
      ],
      "companies": [
        {}
      ],
      "favouriteProjectLists": [
        {}
      ],
      "labels": [
        {}
      ],
      "projects": [
        {}
      ],
      "statuses": [
        {}
      ],
      "taskAssigns": [
        {}
      ],
      "taskLabels": [
        {}
      ]
    }
  ],
  "meta": {}
}
```

See the full [Get User Meta Data action reference](actions/get-user-meta-data.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/onethread/latest/actions/get-user-meta-data).

## Get Auth Token (Email and Password)



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-auth-token-email-and-password/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/onethread/actions/get-auth-token-email-and-password/run', {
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
      "accessToken": "string",
      "refreshToken": "string",
      "success": true,
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Auth Token (Email and Password) action reference](actions/get-auth-token-email-and-password.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/onethread/latest/actions/get-auth-token-email-and-password).
