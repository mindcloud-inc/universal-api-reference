# Aqara Home for EU Universal API Examples

These examples use the MindCloud API key and Aqara Home for EU connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Device Info



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForEU/actions/query-device-info/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForEU/actions/query-device-info/run', {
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
      "code": 1,
      "message": "string",
      "requestId": "string",
      "result": {
        "deviceName": "Ava Chen",
        "did": "string"
      }
    }
  ],
  "meta": {}
}
```

See the full [Get Device Info action reference](actions/query-device-info.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aqaraHomeForEU/latest/actions/query-device-info).

## Create Account



```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForEU/actions/config-auth-create-account/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/aqaraHomeForEU/actions/config-auth-create-account/run', {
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
      "code": 1,
      "message": "string",
      "requestId": "string"
    }
  ],
  "meta": {}
}
```

See the full [Create Account action reference](actions/config-auth-create-account.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/aqaraHomeForEU/latest/actions/config-auth-create-account).
