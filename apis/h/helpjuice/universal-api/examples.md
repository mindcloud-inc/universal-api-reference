# Helpjuice Universal API Examples

These examples use the MindCloud API key and Helpjuice connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Account Settings

Retrieves account settings from Helpjuice.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/get-account-settings/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/get-account-settings/run', {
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
      "account": {}
    }
  ],
  "meta": {}
}
```

See the full [Get Account Settings action reference](actions/get-account-settings.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/helpjuice/latest/actions/get-account-settings).

## Activate User

Activates a user in Helpjuice.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/activate-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "userId": 1,
    "roleId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/helpjuice/actions/activate-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "userId": 1,
      "roleId": "string"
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
      "user": {}
    }
  ],
  "meta": {}
}
```

See the full [Activate User action reference](actions/activate-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/helpjuice/latest/actions/activate-user).
