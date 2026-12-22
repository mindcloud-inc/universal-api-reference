# Wbiztool Universal API Examples

These examples use the MindCloud API key and Wbiztool connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Check Credentials

Checks whether your Wbiztool credentials are valid.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/check-credentials/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/check-credentials/run', {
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
      "message": "string",
      "name": "Ava Chen",
      "status": 1
    }
  ],
  "meta": {}
}
```

See the full [Check Credentials action reference](actions/check-credentials.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wbiztool/latest/actions/check-credentials).

## Connect WhatsApp Number

Connects a WhatsApp account in Wbiztool.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/connect-whats-app-number/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "whatsappNumber": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/wbiztool/actions/connect-whats-app-number/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "whatsappNumber": "string"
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
      "message": "string",
      "status": 1,
      "whatsappClientId": 1
    }
  ],
  "meta": {}
}
```

See the full [Connect WhatsApp Number action reference](actions/connect-whats-app-number.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/wbiztool/latest/actions/connect-whats-app-number).
