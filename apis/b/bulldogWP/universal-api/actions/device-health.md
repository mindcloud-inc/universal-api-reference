# Bulldog-WP: Get session health

Retrieves session health from Bulldog-WP.

```
POST https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Bulldog-WP `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "deviceId": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/bulldogWP/actions/device-health/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "deviceId": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `deviceId` | string | yes | WhatsApp number device ID from Bulldog WP. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "lastOnlineAt": "2026-05-07T12:00:00.000Z",
      "lastSyncAt": "2026-05-07T12:00:00.000Z",
      "lastSyncSeconds": 1,
      "ok": true,
      "operative": true,
      "queue": {},
      "status": "string",
      "subscription": "string",
      "synced": true,
      "uptime": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `lastOnlineAt` | date |  |
| `lastSyncAt` | date |  |
| `lastSyncSeconds` | number |  |
| `ok` | boolean |  |
| `operative` | boolean |  |
| `queue` | object |  |
| `status` | string |  |
| `subscription` | string |  |
| `synced` | boolean |  |
| `uptime` | number |  |

## Native endpoint

Through the native Bulldog-WP API, this operation is `GET /devices/{deviceId}/health` (base URL `https://api.bulldog-wp.co.il/v1`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/device-health.md) for the provider-specific parameters and requirements.

