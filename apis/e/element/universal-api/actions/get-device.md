# Element: Get Device

Retrieves a device from Element.

```
POST https://connect.mindcloud.co/v2/universal/apps/element/actions/get-device/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Element `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/element/actions/get-device/run" \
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
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/element/actions/get-device/run', {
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
| `deviceId` | string | yes | Matrix device ID to retrieve. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "device_id": "string",
      "display_name": "Ava Chen",
      "last_seen_ip": "string",
      "last_seen_ts": 1,
      "user_id": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `device_id` | string |  |
| `display_name` | string |  |
| `last_seen_ip` | string |  |
| `last_seen_ts` | number |  |
| `user_id` | string |  |

## Native endpoint

Through the native Element API, this operation is `GET /_matrix/client/v3/devices/:deviceId` (base URL `{{credentials.homeserverUrl}}`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/get-device.md) for the provider-specific parameters and requirements.

