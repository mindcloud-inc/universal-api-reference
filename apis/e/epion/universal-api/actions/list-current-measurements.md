# Epion: List Current Measurements

Retrieves current device measurements from Epion.

```
POST https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Epion `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/epion/actions/list-current-measurements/run', {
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
      "co2": 1,
      "deviceId": "string",
      "deviceName": "Ava Chen",
      "fwVersion": "string",
      "humidity": 1,
      "pressure": 1,
      "temperature": 1
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `co2` | number | Current CO2 concentration in parts per million. |
| `deviceId` | string | Unique Epion device identifier. |
| `deviceName` | string | Display name of the Epion device. |
| `fwVersion` | string | Firmware version reported by the device. |
| `humidity` | number | Current relative humidity percentage. |
| `pressure` | number | Current atmospheric pressure in hectopascals. |
| `temperature` | number | Current temperature in degrees Celsius. |

## Native endpoint

Through the native Epion API, this operation is `GET /api/current` (base URL `https://api.epion.nl`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-current-measurements.md) for the provider-specific parameters and requirements.

