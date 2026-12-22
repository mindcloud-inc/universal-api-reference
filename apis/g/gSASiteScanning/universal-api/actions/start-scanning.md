# GSA Site Scanning: Start Scanning

Requests a scan device to start sending scan data.

```
POST https://connect.mindcloud.co/v2/universal/apps/gSASiteScanning/actions/start-scanning/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a GSA Site Scanning `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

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

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `connectionId` | string | yes | Connection ID created for the device on which scanning should start. Example: `00000000-0000-0000-0000-000000000000`. |

## Response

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

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `accessExpiryTime` | date | The expiry time for the granted exclusive access to scan data from this device. |

## Native endpoint

Through the native GSA Site Scanning API, this operation is `POST /scan/v2/startscanning` (base URL `https://api.sitaflex.aero`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/start-scanning.md) for the provider-specific parameters and requirements.

