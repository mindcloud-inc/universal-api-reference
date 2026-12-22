# Flespi: List device telemetry



```
POST https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-device-telemetry/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Flespi `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-device-telemetry/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/flespi/actions/list-device-telemetry/run', {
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



## Response

```json
{
  "success": true,
  "data": [
    {
      "device_id": 1,
      "name": "Ava Chen",
      "result": [
        {}
      ],
      "value": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `device_id` | number | Device ID. |
| `name` | string | Telemetry name. |
| `result` | array<object> | Flespi response result items. |
| `value` | string | Telemetry value. |

## Native endpoint

Through the native Flespi API, this operation is `GET /gw/devices/all/telemetry/all` (base URL `https://flespi.io`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-device-telemetry.md) for the provider-specific parameters and requirements.

