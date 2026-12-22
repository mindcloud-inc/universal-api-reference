# Tiliter: List Devices

Retrieves devices from the Tiliter Recognition API.

```
POST https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-devices/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Tiliter `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-devices/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/tiliter/actions/list-devices/run', {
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
      "devices": [
        {
          "cameras": [
            "string"
          ],
          "departments": [
            "string"
          ],
          "deviceId": "string",
          "operationalMode": "string",
          "storeId": "string"
        }
      ]
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `devices` | array<object> |  |
| `devices[].cameras` | array<string> |  |
| `devices[].cameras[]` | string |  |
| `devices[].departments` | array<string> |  |
| `devices[].departments[]` | string |  |
| `devices[].deviceId` | string |  |
| `devices[].operationalMode` | string |  |
| `devices[].storeId` | string |  |

## Native endpoint

Through the native Tiliter API, this operation is `GET /devices/` (base URL `https://recognition.services.tiliter.com/v1/15`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-devices.md) for the provider-specific parameters and requirements.

