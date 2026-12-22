# GSA Site Scanning Universal API Examples

These examples use the MindCloud API key and GSA Site Scanning connection described in [authentication.md](authentication.md). Replace `$CONNECTION_ID` with the connection ID you copied from the Connections page.

## Get Scan Device

Retrieves a scan device by device ID.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/get-scan-device/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "scanner-123"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/get-scan-device/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "scanner-123"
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
      "deviceId": "string",
      "deviceInUse": true,
      "deviceStatus": "string"
    }
  ],
  "meta": {}
}
```

See the full [Get Scan Device action reference](actions/get-scan-device.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gSASiteScanning/latest/actions/get-scan-device).

## Start Scanning

Requests a scan device to start sending scan data.

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/start-scanning/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "connectionId": "00000000-0000-0000-0000-000000000000"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/start-scanning/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "connectionId": "00000000-0000-0000-0000-000000000000"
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
      "accessExpiryTime": "2026-05-07T12:00:00.000Z"
    }
  ],
  "meta": {}
}
```

See the full [Start Scanning action reference](actions/start-scanning.md), or [try it interactively](https://mindcloud.co/docs/universal/rest/gSASiteScanning/latest/actions/start-scanning).
