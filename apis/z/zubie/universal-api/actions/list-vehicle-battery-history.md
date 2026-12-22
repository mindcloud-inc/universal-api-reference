# Zubie: List Vehicle Battery History

Retrieves vehicle battery history from Zubie.

```
POST https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-vehicle-battery-history/run
```

Authenticate with `Authorization: Bearer $MINDCLOUD_API_KEY` and send a Zubie `connectionId` in the JSON body ([setup](../authentication.md)).

## Example request

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-vehicle-battery-history/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {
    "vehicle_key": "string"
  }
}'
```

```js
const response = await fetch('https://connect.mindcloud.co/v2/universal/apps/zubie/actions/list-vehicle-battery-history/run', {
  method: 'POST',
  headers: {
    Authorization: `Bearer ${process.env.MINDCLOUD_API_KEY}`,
    'Content-Type': 'application/json'
  },
  body: JSON.stringify({
    connectionId,
    arguments: {
      "vehicle_key": "string"
    }
  })
});

const { success, data } = await response.json();
```

## Inputs

Arguments go in the `arguments` object of the JSON body ([conventions](../arguments.md)).

| Key | Type | Required | Description |
| --- | --- | --- | --- |
| `vehicle_key` | string | yes | Unique vehicle key. |

## Response

```json
{
  "success": true,
  "data": [
    {
      "battery_level": 1,
      "battery_volts": 1,
      "timestamp": "string"
    }
  ],
  "meta": {}
}
```

### Response fields

| Key | Type | Description |
| --- | --- | --- |
| `battery_level` | number |  |
| `battery_volts` | number |  |
| `timestamp` | string |  |

## Native endpoint

Through the native Zubie API, this operation is `GET /vehicle/{vehicle_key}/battery-history` (base URL `https://api.zubiecar.com/api/v2/zinc`). The Universal API call above is translated to it by MindCloud, including authentication. See the [native action reference](../../native-api/actions/list-vehicle-battery-history.md) for the provider-specific parameters and requirements.

