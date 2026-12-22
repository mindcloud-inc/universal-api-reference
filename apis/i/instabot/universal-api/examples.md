# Instabot Universal API Examples

These examples use the MindCloud API key and Instabot connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Application Info

Retrieves application details from Instabot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-application-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/get-application-info/run', {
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
      "agencyId": 1,
      "applicationName": "Ava Chen",
      "devCompanyId": 1,
      "hideBrandedFooterInChat": true,
      "version": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Application Info action reference](actions/get-application-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instabot/latest/actions/get-application-info).

## Create User

Creates a new user in Instabot.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/instabot/actions/create-user/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "username": "Ava Chen",
    "userpassword": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/instabot/actions/create-user/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "username": "Ava Chen",
      "userpassword": "string"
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
      "objectId": 1
    }
  ],
  "meta": {}
}
```

See the full [Create User action reference](actions/create-user.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/instabot/latest/actions/create-user).
