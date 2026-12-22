# GSA Site Scanning: Get Scan Device

Retrieves a scan device by device ID.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/get-scan-device/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Site Scanning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | Device identifier. Example: `scanner-123`. |

## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `deviceId` | string | The identifier of the device. |
| `deviceInUse` | boolean | Whether the device is in use. |
| `deviceStatus` | string | The status of the device. |

## Native endpoint

Through the native GSA Site Scanning API, this operation is `GET /scan/v2/device/:deviceId` (base URL `https://api.sitaflex.aero`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-scan-device.md) for the provider-specific parameters and requirements.

