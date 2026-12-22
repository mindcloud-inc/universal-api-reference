# Pinghome Universal API Examples

These examples use the MindCloud API key and Pinghome connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Customer Profile

Retrieves customer profile information from Pinghome.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/get-customer-profile/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/get-customer-profile/run', {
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
  "data": [],
  "meta": {}
}
```

See the full [Get Customer Profile action reference](actions/get-customer-profile.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pinghome/latest/actions/get-customer-profile).

## Change Uptime Monitor Status

Updates uptime monitor status in Pinghome.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/change-uptime-monitor-status/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "id": "string",
    "enabled": true
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/pinghome/actions/change-uptime-monitor-status/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "id": "string",
      "enabled": true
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

See the full [Change Uptime Monitor Status action reference](actions/change-uptime-monitor-status.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/pinghome/latest/actions/change-uptime-monitor-status).
